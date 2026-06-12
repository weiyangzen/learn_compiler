# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ldnf1_bf16.c

## Purpose
This test file validates GCC AArch64 SVE lowering for non-faulting typed load that preserves the element width of the chosen ACLE vector type into bfloat16 lanes. It is an assembly-pattern test rather than a behavioral runtime test: each wrapper function exists to prove that a specific ACLE spelling produces the expected mnemonic and addressing mode.

## Important APIs/Data Structures
- Macros: `TEST_LOAD`.
- Intrinsics under test: `svldnf1`, `svldnf1_bf16`, `svldnf1_vnum`, `svldnf1_vnum_bf16`.
- Vector/result types referenced in the file: `svbfloat16_t`.
- The test bodies consistently model SVE predicate `p0`, vector operands/results in `z0`/`z1`, and scalar address inputs in `x0`/`x1`.

## Control Flow
Every wrapper produced by `TEST_LOAD` is straight-line: load through one ACLE intrinsic, return the vector result, and let the final dg check compare the implementation against the annotated assembly pattern. The sequence moves through plain base-pointer loads, pointer-plus-index address formation, vnum forms that move by whole vector lengths, positive and negative VL-scaled displacements, both typed and overloaded non-faulting ACLE spellings.

## Dependencies
- Includes only `test_sve_acle.h`, which provides the `TEST_LOAD*` scaffolding and the `check-function-bodies` test harness glue.
- The file is skipped when `-DSTREAMING_COMPATIBLE` is present, so the coverage deliberately excludes streaming-compatible configurations.
- The final assembly-body check is gated to non-ILP32 targets with `{ target { ! ilp32 } }`.
- The expected backend surface is encoded directly in regex comments for `ldnf1h`, `ret`, `add`, `incb`, `decb`, `cntb`, `madd`.

## Integration Points
- This file exercises the non-faulting load path, tying ACLE overload resolution to the backend’s `ldnf1*` instruction selection and VL-scaled addressing support.
- Because the source pairs typed names like `svldnf1_f32` with overloaded forms like `svldnf1`, it also validates the ACLE overloaded-name front end.

## Risks
- The regexes assume specific choices for VL-based address updates such as `inc*`, `dec*`, `add`, or `madd`; alternative legal code generation can create brittle failures.
- The overloaded `svldnf1` spellings add front-end name-resolution risk on top of backend instruction-selection risk.
- Specialized element types such as `bf16` depend on target support being wired through the front end and may be more fragile than integer or IEEE float cases.

## Test/Build Signals
- The file defines 16 test function(s): `ldnf1_bf16_base`, `ldnf1_bf16_index`, `ldnf1_bf16_1`, `ldnf1_bf16_7`, `ldnf1_bf16_8`, `ldnf1_bf16_m1`, ....
- Successful compilation should produce assembly matching regex comments centered on the `ldnf1h` instruction with the predicate form `p0/z`.
- VL-scaling signals come from helper(s) `svcnth`, which drive the positive/negative displacement and `vnum` coverage.
- Build-time success implies the typed `svldnf1_*` names and the overloaded `svldnf1`/`svldnf1_vnum` forms resolve to the same instruction family.
