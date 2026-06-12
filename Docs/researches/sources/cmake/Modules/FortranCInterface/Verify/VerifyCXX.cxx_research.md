# Research: sources/cmake/Modules/FortranCInterface/Verify/VerifyCXX.cxx

## Purpose
This file adds a minimal C++ translation unit to the mixed-language verification harness. It exists to prove that a C++ compiler can participate in the same link as the Fortran compiler, which is a stricter test than the C-only verification path.

## Important APIs/data structures
- Exported function: `extern "C" void VerifyCXX(void)`.
- Uses C++ allocation/deallocation syntax: `delete new int;`.
- `extern "C"` is the key API choice because it forces a C-callable symbol spelling for `main.c`.

## Control flow
The function allocates an `int`, deletes it, and returns. That tiny operation is enough to require real C++ runtime support without introducing extra dependencies or observable state.

## Dependencies
- C++ language runtime and compiler.
- Included conditionally by the verification `CMakeLists.txt` only when `VERIFY_CXX` is enabled.

## Integration points
`main.c` declares `VerifyCXX()` when `VERIFY_CXX` is defined and calls it before calling the Fortran symbol. This makes the final executable exercise C, C++, and Fortran linkage in one program.

## Risks
- The file’s only real risk is that it may fail for toolchains with incompatible C++ runtime or linker integration, but that is exactly what the verification step is supposed to detect.
- If `extern "C"` were removed, name mangling would break the C caller immediately.

## Test/build signals
Compilation of this file is the signal that CXX was enabled successfully. Successful linkage and the ability to run `delete new int;` show that the C++ runtime and Fortran runtime can coexist in the verification executable.
