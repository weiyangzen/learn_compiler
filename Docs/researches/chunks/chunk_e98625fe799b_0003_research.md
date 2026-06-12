# Chunk Research: chunk_e98625fe799b_0003

Source: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 9015-12217

## Scope

This chunk is the tail of `main()` for the MIPS MSA/FPU test program. It continues a large generated-style sequence of inline-assembly test macro invocations under `#if defined(__mips_msa)`, then closes with the non-MSA fallback message and `return 0`.

The chunk starts mid-sweep in the `fmsub.w` cases, so its first visible statement depends on earlier lines for the beginning of that instruction group and for the surrounding `main()` state setup.

## APIs and Macro Surfaces

The chunk does not define new functions or types. It consumes file-local test macros defined earlier:

- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` drives ternary MSA floating-point operations. In this chunk it covers `fmsub.w` and `fmsub.d`, loading destination/source/target vector registers from offsets in `dataf` or `datad`, executing the instruction, storing the destination register to global `out`, reading `msacsr`, and printing operands/result/status.
- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` drives three-register operations where the destination is initialized by loading and bit-inverting an input lane before the actual instruction. In this chunk it is used for `ftq.h`, `ftq.w`, `fexdo.h`, and `fexdo.w`.
- `TEST_2RF(instruction, data, offset, WD, WS)` drives two-register operations, loading one vector input from `data`, executing the instruction, storing `WD` to `out`, and printing result plus `msacsr`.
- `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` are specialized two-register `frsqrt` checks. They seed `frsqrt_exp`, execute `frsqrt.w` or `frsqrt.d`, store into `frsqrt_out`, compare against expected bit patterns with `withinEpsOfF` or `withinEpsOfD`, and print `PASS` or `FAIL`.
- `TEST_MSA_FPU_REG32/64(WS)` and `TEST_FPU_MSA_REG32/64(WS)` exercise overlap/alias behavior between MSA vector register names `$wN` and scalar FPU register names `$fN`.

The chunk depends on globals declared before the range: `out[2]`, `msacsr`, `flt`, `flto`, `dbl`, `dataf`, `datad`, `data16`, `frsqrt_out`, and `frsqrt_exp`. It also depends on helper functions `withinEpsOfF` and `withinEpsOfD` for the `frsqrt` pass/fail checks.

## Instruction Coverage

Observed invocation counts in this line range:

- `TEST_3RF_3("fmsub.w", ...)`: 612 calls, lines 9015-9626. This is a continuation from a previous chunk.
- `TEST_3RF_3("fmsub.d", ...)`: 1000 calls, lines 9627-10626.
- `TEST_3RF("ftq.h", ...)`: 9 calls, lines 10627-10635.
- `TEST_3RF("ftq.w", ...)`: 9 calls, lines 10636-10644.
- `TEST_3RF("fexdo.h", ...)`: 9 calls, lines 10645-10653.
- `TEST_3RF("fexdo.w", ...)`: 9 calls, lines 10654-10662.
- `TEST_2RF(...)`: 896 calls across conversions, extraction, reciprocal/log/sqrt, and rounding/conversion instructions, lines 10663-11558.
- `TEST_2RF_FRSQRT_W("frsqrt.w", ...)`: 128 calls, lines 11563-12015.
- `TEST_2RF_FRSQRT_D("frsqrt.d", ...)`: 128 calls, lines 11627-12079.
- MSA/FPU overlap macros: 128 calls total, lines 12085-12212.

The `TEST_2RF` instruction groups are 32 calls each for `.w` and `.d` variants where present:

- Integer-to-floating conversion: `ffint_s.w`, `ffint_s.d`, `ffint_u.w`, `ffint_u.d`.
- Unary floating operations: `flog2.w`, `flog2.d`, `frint.w`, `frint.d`, `frcp.w`, `frcp.d`, `fsqrt.w`, `fsqrt.d`.
- Floating-to-integer conversion: `ftint_s.w`, `ftint_s.d`, `ftint_u.w`, `ftint_u.d`, `ftrunc_s.w`, `ftrunc_s.d`, `ftrunc_u.w`, `ftrunc_u.d`.
- Half/single-lane expansion/extraction-like operations: `fexupl.w`, `fexupl.d`, `fexupr.w`, `fexupr.d`, `ffql.w`, `ffql.d`, `ffqr.w`, `ffqr.d`.

## Control Flow

There are no loops in this chunk; control flow is a straight-line sequence of macro expansions inside `main()`.

Each macro expands into an inline assembly block followed by a `printf` or pass/fail branch. For most instruction groups, the program prints raw result vectors and the current `msacsr`. For `frsqrt`, the macros compare actual output against literal expected values and print `PASS`/`FAIL`.

The `msacsr` rounding/control state is changed explicitly in the `frsqrt` section:

- The first visible `frsqrt` block begins at line 11563 and uses whatever `msacsr` value was established before the chunk-local `msacsr = 1` assignment. The start of this control context is outside this chunk.
- `msacsr = 1` appears immediately before the `frsqrt` calls beginning at line 11693.
- `msacsr = 2` appears at line 11822.
- `msacsr = 3` appears at line 11952.

After `frsqrt`, the program runs register overlap tests, then exits the MSA-enabled branch. If the file is compiled without `__mips_msa`, the `#else` branch at lines 12213-12214 prints `This test requires MSA extension.`. `main()` returns `0` at line 12216 regardless of branch.

## State and Data Flow

The main data sources are global vectors:

- `dataf`: single-precision test payloads, including finite values, signed zeros, infinities, subnormals, qNaN, and sNaN.
- `datad`: double-precision test payloads with similar edge values.
- `data16`: packed half-precision-like payloads used by `fexupl.w` and `fexupr.w`.

The macro invocations choose byte offsets into these arrays. Common offset grids are `0..72` for `dataf` and `data16` and `0..144` for `datad`, matching 128-bit vector loads with adjacent 64-bit words printed from the selected offset.

Global output state is reused:

- `out[0]`/`out[1]` receive most vector results via `st.d`.
- `msacsr` is both input to `ctcmsa $1, %2` and output from `cfcmsa %2, $1` inside test macros, so it carries status/control bits between calls unless overwritten by explicit assignments.
- `frsqrt_exp` is assigned expected result halves before each `frsqrt` call; `frsqrt_out` receives actual output.
- `flt`, `flto`, and `dbl` are scratch scalar values for MSA/FPU register alias tests.

The inline assembly clobbers `$t0` and `memory`, but it does not list MSA/FPU registers as C clobbers; the tests intentionally use literal MSA/FPU register names in the assembly template.

## Dependencies

Compile-time dependency:

- The substantive path requires `__mips_msa`. Without it, this chunk only emits the fallback message and returns.

Runtime/architecture dependencies:

- MIPS MSA instructions including `ctcmsa`, `cfcmsa`, `ld.d`, `st.d`, `xori.b`, `copy_s.w`, `ldi.b`, and the tested floating-point instructions.
- MIPS FPU load/store instructions `lwc1`, `swc1`, `ldc1`, and `sdc1` for overlap tests.

Library dependencies:

- `printf` from `<stdio.h>`.
- `isnan`/`fpclassify` and `FP_SUBNORMAL` from `<math.h>` through the earlier `withinEpsOfF`/`withinEpsOfD` helpers.
- `abs`/`labs` from `<stdlib.h>` through those helpers.

## Risks and Edge Cases

- The chunk begins mid-`fmsub.w` coverage. Any merged per-file report must account for the missing start of the `fmsub.w` matrix in the previous chunk.
- `msacsr` is stateful. Most macros read back and print modified `msacsr`; later tests may inherit exception/status bits unless the earlier code or explicit assignments clear them. The precise starting `msacsr` for the first visible line is outside this chunk.
- The `frsqrt` tests are sensitive to rounding/control mode. Expected constants differ by `msacsr` setting, often by one least-significant bit, and the helper functions allow epsilon/NaN/subnormal tolerance rather than strict full-vector bit equality.
- The macros type-pun data and output storage through `float*`, `double*`, and integer pointers. This is conventional for this low-level test, but it depends on target ABI size/alignment/endian behavior matching the expected output format.
- Register overlap tests intentionally rely on architecture-specific aliasing between `$wN` and `$fN`. Results may vary on toolchains or simulators that model MSA/FPU register files differently.
- The inline assembly omits explicit MSA/FPU register clobbers because registers are part of the operand text rather than C operands. Optimizer interaction is mitigated by `volatile` and `memory`, but correctness still depends on compiler support for these MIPS register names and assembler syntax.

## Unresolved Cross-Chunk References

- The opening context for `main()`, initial `msacsr = 0`, local variable declaration `int i`, and many earlier instruction groups are outside this chunk.
- The first 388 calls of the `fmsub.w` matrix are outside this chunk; this chunk only contains the remainder.
- The comment or assignment immediately before the first `frsqrt` block is outside the local slice, so the exact intended `msacsr` label for lines 11563-11691 must be resolved from the previous chunk.
- Definitions of all macros and helpers are above the chunk. This report used those earlier definitions only to interpret the visible invocations.
