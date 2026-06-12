# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sel_bf16_x2.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for predicate-driven lane select op. It defines 9 focused test cases that call svsel, svsel_bf16_x2 and then checks that compilation lowers them to the expected mov, sel patterns over 2-vector tuple forms, predicate-numbered selection forms using 16-bit elements.

## Important APIs/Data Structures
- ACLE intrinsics under test: svsel, svsel_bf16_x2.
- Test harness macros used: TEST_XN; these macros synthesize wrapper functions whose bodies are matched by `check-function-bodies` comments.
- Key expected instructions: mov, sel; surrounding `mov`, `add`, or `sub` setup is part of the acceptance criteria when present.
- Data-structure focus: tuple vector types whose register grouping matters, even though the wrappers themselves are emitted through the generic `TEST_XN` harness.

## Control Flow
- Each `TEST_*` macro expands to a tiny wrapper that evaluates one intrinsic call and immediately returns the result; there is no runtime branching beyond whatever address or register shuffling the compiler introduces.
- The wrappers vary predicate numbers and register-group placements so the compiler must either use the predicate directly or copy low predicates into numbered `pn` form before issuing `sel`.
- Representative wrapper labels in this file include sel_z0_pn0_z0_z4, sel_z0_pn7_z0_z4, sel_z0_pn8_z4_z28, sel_z4_pn8_z18_z0.

## Dependencies
- Local dependency: `test_sme2_acle.h`, which supplies the `TEST_*` macro definitions and the ACLE type aliases referenced in each wrapper.
- Target feature dependency is carried by the testsuite driver and the intrinsic selection itself rather than a local pragma in this file.
- DejaGnu dependency: `dg-final { check-function-bodies ... }` drives regex matching against generated assembly.

## Integration Points
- Front-end integration: the C parser and AArch64 ACLE builtin mapping must recognize every intrinsic in this file and assign the correct tuple or vector type.
- Middle-end/back-end integration: register allocation and AArch64 SME2 instruction selection must preserve tuple grouping, tile indices, and predicate/register constraints while still producing the regex-matched instruction sequence.
- Predicate integration point: low predicate values such as `p0` and `p7` may need copies into architectural `pn` operands before `sel`, and those copies are part of the tested contract.

## Risks
- These tests are regex-based assembly checks, so they can miss semantic problems that still happen to print the same mnemonic sequence, and they can also fail on benign scheduler or register-allocation changes if the regexes are too tight.
- Predicate renaming is the main risk; incorrect `p` to `pn` handling would only appear in cases that start from low predicate registers, which this file deliberately exercises.
- Awkward destination register cases depend on register shuffles remaining legal; backend changes around tuple move legalization are likely to surface here first.

## Test/Build Signals
- Primary signal: `check-function-bodies` validates 9 wrapper functions against regexes that require mov, sel.
- Build mode signal: the file relies on default compilation plus the final assembly-body matcher.
- Coverage signal: the matcher checks both direct `pn8`/`pn15` usage and copied low predicates, which helps catch predicate-bank lowering regressions.
