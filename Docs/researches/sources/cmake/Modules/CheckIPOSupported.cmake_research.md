# Research: sources/cmake/Modules/CheckIPOSupported.cmake

## Purpose
Implements `check_ipo_supported()`, which validates whether interprocedural optimization / link-time optimization can be enabled for the requested languages on the current generator and toolchain.

## Important APIs/Data Structures
Important entry points are `_ipo_not_supported`, `_ipo_run_language_check`, and `function(check_ipo_supported)`. Key data include `RESULT` and `OUTPUT` argument handling, language-to-extension maps such as `_C_ext`, `_CXX_ext`, and `_Fortran_ext`, and the tiny source payload files under `CheckIPOSupported/` used for the actual probe build.

## Control Flow
The module parses caller intent, checks generator and policy preconditions, then runs per-language IPO probes using small helper projects and payload sources. Each language check compiles and links miniature programs with IPO enabled, captures tool output, and either returns success or routes the failure through `_ipo_not_supported` so callers get a structured result or fatal error.

## Dependencies
It depends on the surrounding language-enablement state, `try_compile()` support for the current generator, and the helper source files `foo.c`, `foo.cpp`, `main.c`, and `main.cpp` included in this subset.

## Integration Points
Projects use it before setting `INTERPROCEDURAL_OPTIMIZATION` so they can fail early or degrade gracefully based on actual toolchain support.

## Risks
IPO support is generator-, compiler-, and archiver-sensitive, so cached results can become stale after toolchain changes. The probe is also only as representative as the helper payloads and the compiler flags chosen by the module.

## Test/Build Signals
Signals are the `RESULT`/`OUTPUT` variables or fatal diagnostics, plus successful `try_compile()` of the small IPO test project.
