# Research: sources/cmake/Modules/FortranCInterface/Verify/main.c

## Purpose
This is the driver for the mixed-language verification executable. It exercises the end-to-end calling path by invoking a native C helper, an optional C++ helper, and the Fortran routine exposed through the generated mangling header.

## Important APIs/data structures
- Declares `VerifyC()`, optional `VerifyCXX()`, and `VerifyFortran()`.
- Includes generated header `VerifyFortran.h`, which encodes the detected symbol mangling.
- Standard entry point: `int main(void)`.

## Control flow
`main()` executes a simple sequence:
1. Call `VerifyC()`.
2. If `VERIFY_CXX` is defined, call `VerifyCXX()`.
3. Call `VerifyFortran()`.
4. Return success.

The file therefore validates both native-language linkage and the generated Fortran symbol bridge.

## Dependencies
- Internal sources: `VerifyC.c`, optionally `VerifyCXX.cxx`, and `VerifyFortran.f`.
- Generated header from `FortranCInterface_HEADER()`.
- Preprocessor symbol: `VERIFY_CXX`.

## Integration points
This source is built into target `VerifyFortranC`. `FortranCInterface_VERIFY()` uses that executable’s successful build as the compatibility decision for C/Fortran or C++/Fortran combinations.

## Risks
- The file assumes that the generated header exactly matches the detected mangling. If detection is wrong, the failure surfaces here as an unresolved or miscalled `VerifyFortran`.
- The verification path is intentionally shallow; it proves basic interoperability, not complex ABI scenarios.

## Test/build signals
The main signal is that `try_compile()` can build an executable with this file and its linked companions. When executed manually, the ordered call sequence provides a clear runtime smoke test, though the outer module only requires successful build/link.
