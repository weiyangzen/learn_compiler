# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/ctz.c

## Purpose
- Compiles a focused AArch64 SVE vectorization testcase and validates that GCC lowers the source pattern to the intended SVE form.
- It verifies that count-trailing-zero builtins vectorize into the expected `rbit` plus `clz` sequence across element widths.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `NAME`.
- Macro-generated coverage is driven by `FUNC`, which expands the same source shape over multiple types or operation variants.
- Compiler builtins referenced explicitly: `__builtin_ctzg`, `__builtin_ctz`, `__builtin_ctzll`.
- Data structures are mostly plain C arrays over `stdint.h` integer or floating-point element types, which keeps the testcase centered on vectorizer recognition rather than custom containers.

## Control Flow
- The core control flow is a simple loop-shaped kernel chosen to be vectorizer-friendly, with the interesting behavior coming from the expression inside the loop body rather than from complex branching.
- Instead of running code, the file relies on regex-style `check-function-bodies` comments that describe the expected post-lowering instruction stream for each function.

## Dependencies
- Compilation options encoded in the testcase: `-O3 --param aarch64-autovec-preference=sve-only`.
- Header/source dependencies visible in the file: `stdint.h`.

## Integration Points
- The testcase integrates with DejaGNU scan machinery rather than a bespoke harness, which makes instruction spelling and optimizer dumps part of the contract.

## Risks
- The test is tightly coupled to current code-generation spelling, so harmless backend reshaping could fail the scan even when semantics stay correct.

## Test/Build Signals
- Function-body regex comments are the primary oracle, so the file expects final assembly to match the documented mini-disassembly blocks.
