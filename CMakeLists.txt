
cmake_minimum_required( VERSION 3.25 )

project ( xbrz
    VERSION      1.8
    DESCRIPTION  "XBRZ"
    HOMEPAGE_URL "https://sourceforge.net/projects/xbrz/"
    LANGUAGES    CXX
)

add_library ( xbrz
  SHARED
# STATIC
  xbrz.cpp
  xbrz.h
  xbrz_config.h
  xbrz_tools.h
)

# https://matgomes.com/setting-cpp-standard-cmake/
set_property(TARGET xbrz PROPERTY CXX_STANDARD 17)
set_property(TARGET xbrz PROPERTY CXX_STANDARD_REQUIRED On)
set_property(TARGET xbrz PROPERTY CXX_EXTENSIONS Off)

set_target_properties ( xbrz PROPERTIES
  PUBLIC_HEADER "xbrz.h;xbrz_config.h;xbrz_tools.h"
  VERSION ${CMAKE_PROJECT_VERSION}
#  VERSION 1.8
  SOVERSION ${PROJECT_VERSION_MAJOR}
)

target_include_directories ( xbrz
    PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}"
    PRIVATE
        "${CMAKE_CURRENT_SOURCE_DIR}"
)

#target_link_libraries ( xbrz ${SDL_LIBRARIES} )
#target_link_libraries ( xbrz m )

include( GNUInstallDirs )

install ( TARGETS xbrz
  LIBRARY
    DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  PUBLIC_HEADER
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/xbrz"
  PRIVATE_HEADER
#    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/xbrz"
    DESTINATION FALSE
)

# pkg-config config. generation (.pc)
configure_file(
    xbrz.pc.in
    xbrz.pc
    @ONLY
)

# ... and installation
install(
    FILES "${CMAKE_CURRENT_BINARY_DIR}/xbrz.pc"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig"
)
