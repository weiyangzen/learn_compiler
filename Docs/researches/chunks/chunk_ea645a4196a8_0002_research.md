# Chunk Research: chunk_ea645a4196a8_0002

Source path: `sources/valgrind/none/tests/mips32/fp_r6.c`
Line range: 4852-7300

## Scope

This chunk is a middle-to-end slice of `main()` in the MIPS32 floating-point revision 6 test program. It is guarded by the earlier `#if (__mips_isa_rev >= 6)` that begins near the start of `main()`, and this chunk includes the matching `#endif`, `return 0;`, and closing brace. The first visible line is not a logical test-block boundary: it starts partway through the `cmp.sult.s` test matrix that begins before line 4852.

The chunk contains only compare-instruction test invocations and section labels. There are no new functions, types, arrays, or macros defined here.

## APIs and Test Harness Use

The chunk exercises two macro APIs defined earlier in the file:

- `TEST_CMP_S(instruction, FD, FS, FT, FSval, FTval)` for single-precision compare instructions.
- `TEST_CMP_D(instruction, FD, FS, FT, FSval, FTval)` for double-precision compare instructions.

Both macros emit inline MIPS assembly. They load `FSval` and `FTval` into FPU registers with `l.s` or `l.d`, initialize FCSR register `$31` through `ctc1` with `0xC0000`, execute the string-named compare instruction, read FCSR back through `cfc1`, store destination register `FD` to `out`, and print input bit patterns, output bit pattern, and final FCSR.

Visible test labels are printed with `printf("cmp...")` before each complete instruction family, except the chunk begins after the `cmp.sult.s` label and its first 36 invocations.

## Covered Instructions

Single-precision (`TEST_CMP_S`) coverage in this chunk:

- Partial `cmp.sult.s`: visible lines cover `flt[3]` through `flt[11]` as left operands against all `flt[0]` through `flt[11]`; the `flt[0]` through `flt[2]` rows are in the previous chunk.
- Complete `cmp.sle.s`, `cmp.sule.s`, `cmp.sor.s`, `cmp.sune.s`, and `cmp.sne.s` matrices.

Double-precision (`TEST_CMP_D`) coverage in this chunk:

- Complete `cmp.saf.d`, `cmp.sun.d`, `cmp.seq.d`, `cmp.sueq.d`, `cmp.slt.d`, `cmp.sult.d`, `cmp.sle.d`, `cmp.sule.d`, `cmp.sor.d`, `cmp.sune.d`, and `cmp.sne.d` matrices.

Each complete matrix uses the 12 values in the global `flt[]` or `dbl[]` arrays as both left and right operands, yielding 144 macro calls per complete instruction family. Because each family also has one `printf` label containing the instruction name, text counts show 145 occurrences for complete families. This chunk contains 828 `TEST_CMP_S` calls and 1584 `TEST_CMP_D` calls.

## Control Flow

Control flow is linear and generated-style:

1. Continue the `cmp.sult.s` matrix that started before this chunk.
2. Print a heading for each subsequent compare instruction.
3. Execute repeated macro calls over operand index pairs.
4. End the MIPS ISA revision guard with `#endif`.
5. Return `0` from `main()`.

There are no branches, loops, function calls beyond `printf` and macro-expanded inline assembly, or local decisions inside this chunk. The apparent operand iteration is manually expanded source text rather than a runtime loop.

## State

State used by this chunk is inherited from earlier file scope and `main()`:

- `flt[]`: 12 `unsigned` bit patterns representing single-precision test inputs, including infinities, signed zero, subnormal-like patterns, quiet NaN-like patterns, and positive/negative finite values.
- `dbl[]`: 12 `unsigned long long` bit patterns representing double-precision test inputs with analogous special values and finite values.
- FPU registers `f0` through `f24` are named in macro arguments. The macros list the selected registers as clobbers.
- FCSR `$31` is reset to `0xC0000` for every compare test before executing the instruction and then read back for reporting.
- Local `rm` exists in `main()` from earlier code but is not used by these compare macros.

The compare instructions write a boolean-like floating-point destination encoding into `FD`; the macros store that destination register as raw integer bits and print it.

## Dependencies

Compile-time and runtime dependencies visible or implied by this chunk:

- MIPS target with ISA revision 6 support, since all work in this chunk is under `#if (__mips_isa_rev >= 6)`.
- Compiler support for GCC-style inline assembly, MIPS FPU register names, `l.s`, `l.d`, `ctc1`, `cfc1`, `s.s`, `s.d`, and the R6 compare mnemonics.
- Standard C `stdio.h` for `printf`.
- Earlier macro definitions for `TEST_CMP_S` and `TEST_CMP_D`.
- Earlier global arrays `flt[]` and `dbl[]`.

The file is intended as a Valgrind none/tests MIPS32 instruction-behavior regression test. The chunk itself does not assert expected values; it produces deterministic textual output for comparison by the surrounding test harness.

## Risks and Edge Cases

- The chunk boundary splits the `cmp.sult.s` matrix. Any merged report must combine the previous chunk to recover the full `cmp.sult.s` single-precision coverage and its printed heading.
- The inline assembly uses stringized FPU register operands and memory constraints. Portability is intentionally low: non-MIPS, pre-R6 MIPS, or compilers without compatible inline assembly will not build this path.
- FCSR is forcibly initialized for every macro call. This improves isolation between test cases, but any architectural side effect not captured by FCSR/output register state is not checked here.
- The raw operand arrays include NaN, infinity, signed zero, and unusual payload/subnormal bit patterns. These are central to ordered/unordered compare coverage, but expected semantics are implicit in the instruction set and external golden output, not documented in this chunk.
- The test is heavily duplicated manually expanded source. A single typo in one register tuple, operand index, or instruction string can silently reduce coverage symmetry; there is no local generator or loop to enforce the matrix pattern.
- Destination registers overlap with later source/destination register choices across calls. The macros load both operands before each instruction and clobber the named registers, so call-to-call data dependence should be avoided, but correctness relies on the macro expansion staying intact.

## Unresolved Cross-Chunk References

- The start of `main()`, the `#if (__mips_isa_rev >= 6)` opener, and earlier non-compare tests are outside this chunk.
- Macro definitions for `TEST_CMP_S` and `TEST_CMP_D` are outside this chunk and must be read with earlier lines to understand the assembly side effects and output format.
- Global test data arrays `flt[]` and `dbl[]` are outside this chunk.
- The first part of `cmp.sult.s` is outside this chunk; this slice starts with `flt[3]` as the left operand.
- Any expected-output file or Valgrind test runner metadata is outside this source chunk, so pass/fail criteria are not visible here.
