# Research: sources/cmake/Modules/CMakeFindBinUtils.cmake

## Purpose
This module discovers the archiver, linker, manifest tool, strip/nm/objdump-style utilities, and other binary tools that should accompany the currently selected language compiler. It is the central tool-resolution layer that turns compiler identity and toolchain prefixes into concrete program paths.

## Important APIs/data structures
The two local helpers are `__resolve_tool_path(CMAKE_TOOL SEARCH_PATH DOCSTRING)` and `__resolve_linker_path(type name search_path doc)`. The main data structures are `_CMAKE_TOOL_VARS`, per-tool candidate lists such as `_CMAKE_AR_NAMES` and `_CMAKE_LINKER_NAMES`, plus resolved cache entries like `CMAKE_AR`, `CMAKE_RANLIB`, `CMAKE_LINKER`, `CMAKE_MT`, `CMAKE_NM`, `CMAKE_OBJDUMP`, `CMAKE_OBJCOPY`, `CMAKE_READELF`, `CMAKE_DLLTOOL`, `CMAKE_ADDR2LINE`, `CMAKE_TAPI`, and `CMAKE_INSTALL_NAME_TOOL`.

## Control flow
The module first normalizes any user-specified `CMAKE_LINKER` or `CMAKE_MT` through the toolchain search path. It then branches heavily on compiler identity and host/generator context: MSVC-like toolchains prefer `link`, `lib`, `mt`, and LLVM or Intel variants; Watcom, Pelles, and IAR each define dedicated name sets; all other toolchains build canonical GNU-style utility lists and optionally prepend LLVM, ARMClang, or Emscripten-specific names. After building name candidates with toolchain prefix/suffix combinations, it calls `find_program` for each tool, provides a noop `:` fallback for missing `ranlib`, optionally uses `xcrun --find tapi` on Apple, requires `install_name_tool` when install names are supported, marks cache entries advanced, and publishes backward-compatibility aliases for IAR.

## Dependencies
This file depends on the previously detected compiler id, version, simulate id, frontend variant, `_CMAKE_PROCESSING_LANGUAGE`, and optional `_CMAKE_TOOLCHAIN_PREFIX`, `_CMAKE_TOOLCHAIN_SUFFIX`, and `_CMAKE_TOOLCHAIN_LOCATION`. External dependencies are the candidate binutils executables themselves and, on Apple, `xcrun`.

## Integration points
Nearly every language-determine module includes this file after compiler identification so later information modules can emit archive, link, and inspection commands using concrete tools. The resolved tool paths also flow into generator rule variables such as `CMAKE_<lang>_ARCHIVE_CREATE`, `CMAKE_<lang>_LINK_EXECUTABLE`, and install-name editing logic on Apple platforms.

## Risks
Tool selection is largely heuristic and name-based, so wrappers, mixed toolchains, or unusual cross prefixes can pair a compiler with the wrong binutils. The branching matrix is also broad enough that changes in compiler id or simulate-id semantics can redirect resolution into the wrong family and silently affect downstream link behavior.

## Test/build signals
Success is visible through populated cache entries for the expected utilities, often marked advanced, with `CMAKE_RANLIB` falling back to `:` when absent. Failure is explicit for missing `install_name_tool` on relevant Apple platforms, while subtler mismatches surface later as archive or link command failures despite apparently successful configuration.
