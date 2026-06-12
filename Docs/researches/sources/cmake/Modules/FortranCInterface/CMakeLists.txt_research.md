# Research: sources/cmake/Modules/FortranCInterface/CMakeLists.txt

## Purpose
This is the probe project used by `FortranCInterface` detection. It synthesizes a mixed Fortran/C build that exposes many candidate symbol spellings, then produces an executable whose embedded `INFO:symbol[...]` strings let the outer detection logic infer the active compiler’s mangling convention.

## Important APIs/data structures
- `check_source_compiles(C ...)`: detects whether the C compiler accepts `$` in identifiers.
- Candidate symbol lists: `global_symbols` and `module_symbols`.
- Targets: static libraries `myfort` and `symbols`, plus executable `FortranCInterface`.
- Generated sources: `symbols/<name>.c` files created from `symbol.c.in`.
- Generated file: `exe-$<CONFIG>.cmake`, which records the final executable path for the outer detection script.

## Control flow
The project starts by optionally including a configured `Input.cmake`, then checks `C_SUPPORTS_DOLLAR`. It builds curated lists of known compiler manglings, including extra symbols injected by `FortranCInterface_GLOBAL_SYMBOLS` and `FortranCInterface_MODULE_SYMBOLS`. If Fortran 90 module support exists, it enables additional module-related sources and compile definitions.

It then generates C source files for every candidate symbol spelling that the C compiler can represent, adds a Fortran library supplying canonical routines, adds a `symbols` library that can satisfy candidate names through C stubs or via the Fortran fallback, and finally links an executable that references the required symbols through Fortran code. Compiler-specific workarounds are applied for LFortran and recent GCC LTO behavior. At the end, the project writes a tiny CMake file exporting the executable path for the outer detector.

## Dependencies
- Internal probe sources: `mysub.f`, `my_sub.f`, `mymodule.f90`, `my_module.f90`, `call_sub.f`, `call_mod.f90`, `main.F`, `symbol.c.in`, and several hand-written C stubs in the same directory.
- CMake modules: `CheckSourceCompiles`.
- Compiler-specific behavior: LFortran options, GNU Fortran/C LTO handling, Fortran 90 support detection.

## Integration points
`Detect.cmake` drives this project through `try_compile(PROJECT FortranCInterface TARGET FortranCInterface ...)`. The generated executable and its embedded marker strings are the raw input that the outer detection phase parses into reusable mangling variables.

## Risks
- The correctness of the entire interface detection pipeline depends on the symbol candidate lists being exhaustive enough for real compilers.
- Special handling around `$`, module init symbols, and LTO is evidence that toolchain behavior is brittle and compiler-specific.
- The project assumes `try_compile()` can build and inspect an executable artifact, which may be constrained in unusual cross-compilation environments.

## Test/build signals
Key signals are successful `check_source_compiles()` for `$`, a successful build of target `FortranCInterface`, and generation of `exe-Release.cmake`. The outer detector later treats the executable’s `INFO:symbol[...]` payloads as the definitive signal that the candidate symbols linked and ran as intended.
