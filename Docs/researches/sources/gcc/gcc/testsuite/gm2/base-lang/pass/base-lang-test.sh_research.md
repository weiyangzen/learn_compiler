# Research: sources/gcc/gcc/testsuite/gm2/base-lang/pass/base-lang-test.sh

## Purpose
Automates the GNU Modula-2 bootstrap base-language checks by translating small definition/module pairs and recompiling the generated C++ with strict ODR diagnostics.

## Important APIs/Data Structures
Shell helpers: compile, compile_def, compile_mod, verify, localvar, globalvar, localvarassign, globalvarassign, and 16 more. Key variables configure the bootstrap compiler, source/build roots, and scratch output directories.

## Control Flow
The script defines helper functions (compile, compile_def, compile_mod, verify, localvar, globalvar, localvarassign, globalvarassign, and 16 more) and then runs selected testcase routines; each routine clears scratch state, invokes the bootstrap translator, and fails fast on compile or verification errors.

## Dependencies
Depends on the bootstrap compiler executable, GCC source/build directory layout, and a C++ compiler that accepts `-Wodr -Werror`.

## Integration Points
The script integrates multiple GM2 base-language microtests into one bootstrap verification flow.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior.

## Test/Build Signals
Testsuite mode inferred from path: `pass`. Success depends on every translation and `g++ -Wodr -Werror` verification step returning zero.
