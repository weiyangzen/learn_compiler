# Research: sources/cmake/Tests/CustomCommand/wrapped.h

## Purpose
This file belongs to the broad custom-command regression fixture for generated sources, wrapper tools, command quoting, and build-event ordering and provides declarations or small compile-time contracts that sibling sources consume.

## Important APIs/data structures
- The file relies on simple file-local logic rather than a rich public API surface.

## Control flow
- There is no runtime control flow here; the file contributes declarations, macros, or inline definitions at compile time.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/CustomCommand/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `check_mark.cmake`, `compare_options.cmake`, `empty_command.cxx`, `gen_redirect_in.c`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
