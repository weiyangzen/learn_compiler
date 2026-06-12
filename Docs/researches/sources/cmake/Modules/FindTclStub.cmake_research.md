# Research: sources/cmake/Modules/FindTclStub.cmake

## Purpose
This module locates Tcl, Tk, and ttk stub libraries used to build version-tolerant Tcl extensions. It layers on top of `FindTCL.cmake` rather than performing independent language/runtime discovery.

## Important APIs/Data Structures
- Result variable: `TclStub_FOUND`.
- Cache variables: `TCL_STUB_LIBRARY`, `TK_STUB_LIBRARY`, `TTK_STUB_LIBRARY`.
- Shared search-path lists derived from `TCL_TCLSH`, `TK_WISH`, include paths, and library paths inherited from `FindTCL`.

## Control Flow
The module includes `FindTCL.cmake`, derives version suffixes from the discovered Tcl/Tk executables and libraries, builds `TCLTK_POSSIBLE_LIB_PATHS`, augments them with Windows registry hints, and then runs `find_library` three times for Tcl, Tk, and ttk stub names. It concludes with a strict boolean check: all three stub libraries must exist for `TclStub_FOUND` to become `TRUE`.

## Dependencies
- Direct dependency on `FindTCL.cmake`.
- Standard CMake `find_library`, `get_filename_component`, `string`.
- Windows registry lookup for ActiveTcl/Scriptics installations.

## Integration Points
Consumers typically call `find_package(TclStub)` after or instead of direct Tcl linking when building extensions against the Tcl stubs ABI. The module reuses variables prepared by `FindTCL`, so its behavior is tightly coupled to that module’s search results.

## Risks
The module treats `TTK_STUB_LIBRARY` as mandatory alongside Tcl and Tk stubs, which may be stricter than some extension builds require. Like `FindTCL`, it relies on filename-derived version guesses and legacy installation conventions.

## Test/Build Signals
There is no imported target or FPHSA pass here; the only success signal is whether all three stub library cache entries resolve. If one library is absent, `TclStub_FOUND` is set `FALSE` with no finer-grained diagnostics.
