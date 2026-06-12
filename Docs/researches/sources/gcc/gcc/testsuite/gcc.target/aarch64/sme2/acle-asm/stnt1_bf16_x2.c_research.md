# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/stnt1_bf16_x2.c

## Purpose
This file checks that `svstnt1_bf16_x2` on `svbfloat16x2_t` lowers to the SME2 `stnt1h` non-temporal store form for a two-register tuple. It also cross-checks the generic overloads `svstnt1`, `svstnt1_vnum` so the typed and overloaded entry points share the same code generation.

## Important APIs/Data Structures
- Vector tuple under test: `svbfloat16x2_t` with scalar element type `bfloat16_t`.
- Typed ACLE APIs covered: `svstnt1_bf16_x2`, `svstnt1_vnum_bf16_x2`, `svstnt1_vnum`.
- Generic overloads referenced in each wrapper: `svstnt1`, `svstnt1_vnum`.
- Address-scaling helpers present in source expressions: `svcnth`.
- Assembly primitives asserted by regex comments: `stnt1h`, `ret`, `incb`, `decb`, `addvl`, `mov`, `cntb`, `madd`, `mul`.

## Control Flow
- The file emits 26 `TEST_STORE_COUNT` wrappers; each wrapper forms one address expression, calls the intrinsic, and relies on `check-function-bodies` to match the final assembly.
- Base and indexed-address cases anchor the minimum encoding, while positive-offset cases `stnt1_bf16_1`, `stnt1_bf16_2`, `stnt1_bf16_14` check folded vector-length scaling.
- Negative-offset cases `stnt1_bf16_m1`, `stnt1_bf16_m2`, `stnt1_bf16_m16` verify reverse scaling and out-of-range fallback handling.
- Register-placement cases `stnt1_bf16_z17`, `stnt1_bf16_z22`, `stnt1_bf16_z28` and `stnt1_bf16_pn0`, `stnt1_bf16_pn7`, `stnt1_bf16_pn15` confirm that awkward tuple-source and predicate numbers are normalized before the final store.
- `vnum` wrappers (10 total) mirror the plain-address cases and check both immediate `vnum` folding and runtime `x1` scaling through `cntb`/`madd` or equivalent.
- An `addvl` fallback appears in the out-of-range negative case, showing that the test intentionally accepts address materialization when direct `mul vl` encoding is unavailable.

## Dependencies
- Includes `test_sme2_acle.h`, which provides `TEST_STORE_COUNT` and the shared ACLE asm test harness.
- Uses GCC testsuite `dg-final` matching through `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- The `! ilp32` guard in the directive keeps the test on ABIs where the expected pointer arithmetic and tuple-store addressing patterns are valid.
- Depends on AArch64 SME2 tuple-store support, ACLE tuple types, and vector-length-scaled address folding in the backend.

## Integration Points
This file is an asm-level regression target inside GCC's AArch64 SME2 ACLE tests. Breakage here can come from front-end intrinsic typing, generic overload resolution, address canonicalization, predicate remapping, tuple register moves, or final instruction selection/printing for the store family.

## Risks
- Regex comments intentionally allow multiple equivalent code sequences in some cases, but they still encode specific mnemonics and can break when legal assembly spelling changes.
- The wrappers are tiny and synthetic, so they do not test memory ordering, aliasing, or interactions with surrounding optimized code.
- Address-folding coverage is broad but still curated; unusual constants or mixed arithmetic forms outside these named cases may regress without this file noticing.

## Test/Build Signals
The compile-time pass/fail signal is `check-function-bodies` with `-DCHECK_ASM`; there is no execution-based validation. Success means all 26 wrappers in `sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/stnt1_bf16_x2.c` emitted acceptable `stnt1h` bodies under the expected ABI guard.
