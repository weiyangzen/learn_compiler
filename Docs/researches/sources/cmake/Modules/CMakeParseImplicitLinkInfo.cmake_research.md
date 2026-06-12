# Research: sources/cmake/Modules/CMakeParseImplicitLinkInfo.cmake

## Purpose
- Extracts implicit link libraries, directories, frameworks, object files, and sometimes the linker executable from verbose link output. This is internal CMake infrastructure, but the public wrapper remains stable because `FindOpenMP` leaked it historically.

## Important APIs/Data Structures
- `CMAKE_PARSE_IMPLICIT_LINK_INFO(...)` is the stable wrapper that forwards to `cmake_parse_implicit_link_info2(...)` and republishes selected outputs to the caller’s scope.
- `cmake_parse_implicit_link_info2(...)` is the real parser. It tracks `implicit_libs_tmp`, `implicit_dirs_tmp`, `implicit_fwks_tmp`, `implicit_objs_tmp`, `linker_tool`, and a detailed `log`.
- The parser uses regexes specialized by compiler family flags such as `is_msvc`, `is_gnu`, `is_clang`, `is_cray`, and legacy `LFortran` handling.

## Control Flow
- The function derives a linker-command regex, scans output line-by-line, optionally detects the linker path first, and then parses the first qualifying link line into arguments with `separate_arguments`.
- Each argument is classified into search paths, libraries, framework paths, static-link requests, special MSVC flags, or ignorable tokens. Library search-path reports emitted separately by some linkers are folded in later.
- After parsing, it filters generic runtime libs, resolves `SEARCH_STATIC:` placeholders to absolute archives where possible, canonicalizes absolute paths, removes build-tree internal directories, and exports the cleaned lists plus the log.

## Dependencies
- Relies on `cmake_parse_arguments`, compiler identity variables, `CMAKE_LINKER`, `CMAKE_LINK_STARTFILE`, `CMAKE_SYSTEM_NAME`, and `find_library`.
- Uses host-path normalization on Windows and is aware of Xcode’s link-line quirks.

## Integration Points
- Higher-level compiler-detection code uses the outputs to populate `CMAKE_<LANG>_IMPLICIT_LINK_LIBRARIES`, link directories, framework directories, and sometimes implicit objects.
- The optional linker-path output lets toolchain setup reason about the actual linker behind compiler drivers.

## Risks
- The implementation is regex-heavy and encodes many vendor exceptions, so unsupported output variants can produce partial or misleading implicit-link sets.
- Static-link recovery depends on discovered link directories; if those are incomplete, `SEARCH_STATIC:` fallbacks may stay unresolved.
- Filtering runtime libraries is opinionated and may need updates for new toolchains or runtimes.

## Test/Build Signals
- Success is communicated through populated output variables and a verbose parse log rather than by a dedicated boolean.
- Negative outcomes usually surface later as missing-link flags during compiler detection or incorrect implicit-link metadata in generated platform files.
