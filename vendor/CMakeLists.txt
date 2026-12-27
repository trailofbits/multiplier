#
# Copyright (c) 2023-present, Trail of Bits, Inc.
#
# This source code is licensed in accordance with the terms specified in
# the LICENSE file found in the root directory of this source tree.
#

find_package(Git REQUIRED)

execute_process(COMMAND ${CMAKE_COMMAND} -E make_directory "${MX_VENDOR_INSTALL_DIR}")

# Call after any early return for a system-provided dependency.
function(mx_install_vendor_notices)
  if(MX_ENABLE_INSTALL AND NOT MX_ENABLE_BOOTSTRAP)
    get_filename_component(dependency "${CMAKE_CURRENT_SOURCE_DIR}" NAME)
    install(FILES ${ARGN}
      DESTINATION "${MX_INSTALL_SHARE_DIR}/licenses/multiplier/${dependency}"
    )
  endif()
endfunction()

add_subdirectory(capnproto)
add_subdirectory(gflags)
add_subdirectory(glog)  # Depends on gflags
add_subdirectory(concurrentqueue)
add_subdirectory(reproc)
add_subdirectory(sqlite)
add_subdirectory(zstd)
add_subdirectory(xxhash)
add_subdirectory(rocksdb)  # Depends on zstd, gflags
add_subdirectory(llvm-project)  # Depends on zstd
add_subdirectory(pasta)  # Depends on llvm-project
add_subdirectory(gap)  # Depends on llvm-project
add_subdirectory(intervaltree)

if(MX_ENABLE_RE2)
  add_subdirectory(abseil)
  add_subdirectory(re2)  # Depends on abseil
endif()
