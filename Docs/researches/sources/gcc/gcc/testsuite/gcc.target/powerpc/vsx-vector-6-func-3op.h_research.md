# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-vector-6-func-3op.h

## Purpose
- This header is a shared test fixture that defines helper macros, wrappers, declarations, and expected-value scaffolding used by paired compile and run tests.
- This file belongs to the split VSX builtin validation harness where one file checks exact instruction selection and a paired runnable file checks semantic correctness.
- Local test commentary indicates intent such as: `The goal is to have both compile tests which verify the desired instruction generation and to functionally test the builtins for correctness. This is done in separate test files, vsx-vector-6-func-3op.c and vsx-vector-6-func-3op-run.c. The vsx-vector-6-func-3op.c test file only generates the calls so the instruction counts do not include the counts of the instructions generated as part of the result testing. The result checking code differs for BE/LE.`; `Macro to create call to builtin.`.

## Important APIs/Data Structures
- Uses Altivec/VSX vector types and overloaded intrinsics from `altivec.h`; these types are the main data model the test feeds into the backend.
- `abort()` is the failure signaling API for runnable cases, collapsing any mismatch into a simple non-zero termination visible to DejaGnu.
- Defined functions/macros exposed to the test harness include `DOUBLE_TEST`, `__attribute__`.
- Important vector data shapes mentioned directly in the file: `vector float`, `vector double`, `vector unsigned int`, `vector unsigned short`, `vector int`, `vector short`, `vector unsigned long`, `vector bool long`, `vector unsigned char`.
- Attributes such as `__attribute__ ((noipa))` are part of the contract because they pin optimization or inlining behavior for the backend.

## Control Flow
- Control flow is mostly macro expansion: the header materializes families of wrapper functions or check helpers when included by the companion `.c` files.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `altivec.h`, `stdio.h`, `stdlib.h`.

## Integration Points
- Integrates directly with GCC PowerPC builtin lowering and vector type handling through `altivec.h` overload resolution.
- Its main integration points are the sibling `vsx-vector-6-*` source files that include it to keep compile-only and run-time validation in sync.
- It is coupled to the sibling header/source pair for the same operator family, and the reports for those files should be read together to understand the whole test contract.
- The file directly composes with sibling test fixtures via `altivec.h`, `stdio.h`, `stdlib.h`.

## Risks
- Because multiple tests include the header, a small macro or type change can fan out into many instruction-count or runtime regressions.

## Test/Build Signals
- The main build signal is whether the file compiles/assembles/runs under the stated target constraints without violating any embedded diagnostic expectation.
- There are no explicit scan directives here, so the harness mainly checks success or failure of the requested compile/assemble/run step under the target gate.
