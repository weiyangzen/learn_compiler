# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vperm.pl

## Purpose
- Validates vector permutation lowering, usually by comparing `__builtin_shuffle` results against scalar expectations or by generating exhaustive shuffle test cases.

## Important APIs/Data Structures
- The file keeps its API surface intentionally small: one or more local test functions plus DejaGnu directives are enough to expose the targeted backend behavior.

## Control Flow
- The body contains 5 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.

## Dependencies
- Beyond the standard testsuite harness, the file is intentionally self-contained so a single translation unit can isolate the backend condition being guarded.

## Integration Points
- Its integration point is at source-generation time: maintainers run the Perl script to regenerate permutation include files consumed by the `vperm-*` runtime tests.

## Risks
- The file is intentionally small, but that also means its oracle usually captures one exact backend shape; any broad target cleanup should re-run this test because the contract is narrow and textual.

## Test/Build Signals
- The test relies on standard GCC testsuite compilation success as its minimal build signal.
