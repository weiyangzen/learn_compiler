# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/usmmla_s32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly-regression test for `usmmla_s32`-family intrinsics. It uses embedded expected-assembly comments plus `check-function-bodies` so the compiler must lower `svusmmla_s32` and `svusmmla` to the intended instruction sequence rather than just type-checking the source.

## Important APIs/Data Structures
Primary intrinsics exercised: `svusmmla_s32` and `svusmmla`. Key SVE data types mentioned in the source are `svint32_t`, `svuint8_t`, and `svint8_t`. Test harness macros used here are `TEST_TRIPLE_Z`, `TEST_TRIPLE_Z_REV2`, and `TEST_TRIPLE_Z_REV`; by usage, `test_sve_acle.h` appears to provide wrappers that materialize standalone functions and bind operands to fixed logical registers for pattern matching.

## Control Flow
There is no runtime algorithm. The file is a sequence of macro-instantiated test cases such as `usmmla_s32_tied1`, `usmmla_s32_tied2`, `usmmla_s32_tied3`, and `usmmla_s32_untied`. Each case performs one intrinsic call variant and relies on the block comment immediately above it to describe the exact assembly regex that GCC should emit. Tied/untied operand variants are used to check register coalescing, and the expected instruction mix includes `usmmla`, `mov`, and `movprfx` when needed to preserve operand semantics.

## Dependencies
Direct dependencies visible in the file are `test_sve_acle.h` and the DejaGnu directives `dg-skip-if "" { *-*-*`, `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, and `dg-final { check-function-bodies "**" "" "-DCHECK_ASM"`. The file depends on the GCC testsuite driver honoring those directives during compilation and post-processing.

## Integration Points
Integration is through the GCC testsuite pipeline: the source is compiled for AArch64 SVE, the harness expands the macro cases into callable functions, and DejaGnu compares emitted assembly against the embedded regex blocks. This makes the file a direct contract between ACLE intrinsic naming, GCC builtin selection, register allocation behavior, and final instruction spelling.

## Risks
Coverage is precise but brittle. Regex expectations can fail on benign code-shape changes such as different `movprfx`, `mov`, or spill placement even if semantics stay correct. At the same time, if macro expansion in `test_sve_acle.h` changes, the test can stop stressing the intended tied/untied path. Files like this are best at catching backend lowering regressions for `svusmmla_s32` and `svusmmla` and weaker at validating runtime behavior.

## Test/Build Signals
## Test/build signals
4 explicit test case(s), 3 distinct non-`ret` instruction mnemonic(s) called out in expected assembly, and directives `dg-skip-if "" { *-*-*`, `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, and `dg-final { check-function-bodies "**" "" "-DCHECK_ASM"`. The source has no expected compile diagnostics; success is primarily determined by assembly-body matching after a clean compile.
