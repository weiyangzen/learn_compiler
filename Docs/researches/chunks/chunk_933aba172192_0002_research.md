# Chunk Research: chunk_933aba172192_0002

Source path: `sources/valgrind/none/tests/mips32/mips32_dsp.c`

Line range: 4044-7529

## Scope

This chunk is the tail of `main()` for the MIPS32 DSP ASE standalone test program. It is inside the compile-time guard `#if (__mips==32) && (__mips_isa_rev>=2)` that begins before this chunk, and it closes that guard at line 7526 before returning `0`. The code is not a library surface; its externally visible behavior is process output from a long sequence of inline-assembly instruction probes.

The chunk begins mid-section with final `msubu` accumulator tests from the previous chunk, then covers these printed test groups: `MAQ_S.W.PHR`, `MAQ_SA.W.PHR`, `MAQ_S.W.PHL`, `MAQ_SA.W.PHL`, `MTHI, MTLO, MFHI, MFLO`, `MODSUB`, `MTHLIP`, `MULEQ_S.W.PHL`, `MULEQ_S.W.PHR`, `MULEU_S.PH.QBL`, `MULEU_S.PH.QBR`, `MULQ_RS.PH`, `MULSAQ_S.W.PH`, `MULT`, `MULTU`, `PACKRL.PH`, `PICK.QB`, `PRECEQ.W.PHL`, `PICK.PH`, `PRECEQ.W.PHR`, `PRECEQU.*`, `PRECEU.*`, `PRECRQ.*`, `PRECRQ_RS.PH.W`, `PRECRQU_S.QB.PH`, `RADDU.W.QB`, `RDDSP/WRDSP`, `REPL.*`, `REPLV.*`, `SHILO`, `SHILOV`, `SHLL*`, `SHRA*`, `SHRAV*`, `SHRL*`, `SUBQ*`, and `SUBU*`.

## APIs and Harness Macros

The chunk is implemented almost entirely as invocations of file-local `TESTDSPINST_*` macros defined earlier in the file. The macros compile MIPS DSP instructions via GCC inline assembly, seed input registers/accumulators/DSPControl, execute one instruction or a short setup sequence, read outputs, and print a normalized record.

Macro families used here:

- `TESTDSPINST_AC_RS_RT_DSPC` and `TESTDSPINST_AC_RS_RT_NODSPC`: accumulator tests for `$ac0`-`$ac3`; seed HI/LO with `mthi`/`mtlo`, move `RS`/`RT` inputs, execute multiply/add/subtract instructions, and optionally read DSPControl with `rddsp`.
- `TESTDSPINST_RD_RS_RT_DSPC` and `TESTDSPINST_RD_RS_RT_NODSPC`: three-register ALU/packing/shift/subtract tests; seed two source GPRs and read one destination GPR, optionally clearing and reading DSPControl.
- `TESTDSPINST_RD_RT_NODSPC`, `TESTDSPINST_RD_RT_SA_DSPC`, `TESTDSPINST_RD_RT_SA_NODSPC`, `TESTDSPINST_RD_RT_RS_DSPC`, and `TESTDSPINST_RD_RT_RS_NODSPC`: unary, immediate-shift, and variable-shift forms.
- `TESTDSPINST_HILO`, `TESTDSPINST_MTHLIP`, `TESTDSPINST_SHILO`, and `TESTDSP_SHILOV`: accumulator-specific helpers around HI/LO access, MTHLIP position state, and accumulator shifts.
- `TESTDSPINST_PICK`: runs a compare instruction first to populate DSP condition bits, then executes `pick.qb` or `pick.ph`.
- `TESTDSPINST_RADDU_W_QB`, `TESTDSPINST_RDDSPWRDSP`, and `TESTDSPINST_RD_IMM_NODSPC`: specialized helpers for byte reduction, DSPControl read/write masks, and immediate replication.

No new C functions, global variables, structs, or exported symbols are defined in this chunk.

## Control Flow

Control flow is linear. Each section prints a banner with `printf("-------- ... --------\n")`, then executes a fixed table of macro calls. There are no loops, branches, data-dependent decisions, or early exits in the chunk itself. The only control boundary visible here is the closing `#endif` for the MIPS32/MIPS ISA revision guard, followed by `return 0`.

The test order matters for output comparison because stdout is the observable test artifact. Within each macro invocation, control briefly enters inline assembly; some helpers also execute setup instructions such as `wrdsp`, `mthi`, `mtlo`, comparison instructions, or `rddsp` before printing.

## State and Data

The chunk uses immediate constants as test vectors. Inputs include signed-looking values, boundary patterns, all-ones/all-zeroes, halfword/byte lane patterns, and values intended to exercise saturation, rounding, carry/borrow, DSPControl condition bits, and accumulator HI/LO behavior.

State touched by the inline assembly includes:

- General-purpose registers named in macro arguments, mostly `$t0` through `$t9`.
- DSP accumulators `$ac0` through `$ac3` for multiply/accumulate and HI/LO sections.
- DSPControl via `wrdsp`/`rddsp`, with masks such as `0x3f`, `0x1f`, and specific masks in the `RDDSP/WRDSP` section.
- Compiler-visible local temporaries inside macros such as `out`, `out_hi`, `out_lo`, and `dspCtrl`.

The helpers generally reset the relevant destination register, accumulator, or DSPControl field before each test, so tests are intended to be independent. `PICK.*` intentionally depends on condition bits produced by the immediately preceding compare inside the same macro.

## Dependencies

This chunk depends on:

- Earlier macro definitions in `mips32_dsp.c`, including all `TESTDSPINST_*` helpers listed above.
- A compiler/assembler that accepts MIPS DSP ASE syntax under `.set dsp`.
- Target preprocessor definitions where `__mips == 32` and `__mips_isa_rev >= 2`; otherwise the guarded body is omitted and `main()` just returns `0`.
- Runtime execution on hardware, an emulator, or Valgrind support capable of executing these MIPS32 DSP instructions and exposing the expected DSPControl/accumulator behavior.
- `stdio.h` for `printf`.

The chunk does not use the file's global `mem` array or `ppMem()` directly; memory-oriented tests are outside this line range.

## Risks and Edge Cases

- The code is highly repetitive and table-like. A single wrong immediate, register name, accumulator name, DSPControl expectation, or section label can silently weaken coverage or change golden output.
- Inline assembly clobber lists are hand-maintained by macro definitions outside this chunk. Any mismatch between the instruction string and listed registers can confuse the compiler around register allocation.
- Some tests intentionally use destination/source register aliasing, for example `$t0, $t8, $t0`, to exercise architectural alias behavior. These cases are more sensitive to macro constraints and clobbers.
- DSPControl-sensitive tests assume each macro clears or seeds the relevant control fields before executing. If an earlier macro definition changes reset semantics, many sections in this chunk may become order-dependent.
- The chunk ends the architecture guard. If future edits insert tests after line 7526, they would run even on non-MIPS32/non-rev2 builds unless the guard is extended.
- Expected behavior for saturated, rounded, packed, and accumulator instructions is encoded only as printed outputs, not as assertions in this C file. Correctness likely depends on an external expected-output file or test harness comparison.

## Unresolved Cross-Chunk References

- The chunk starts at line 4044 in the middle of the `MSUBU` test group. The banner and first vectors for that group are in the previous chunk.
- `main()` and the opening `#if (__mips==32) && (__mips_isa_rev>=2)` begin before this chunk. Earlier chunks define all macros and contain the first instruction groups.
- The semantics of `TESTDSPINST_*` macros are inferred from earlier definitions, but exact maintenance implications belong to the chunk containing those macro definitions.
- External expected-output files, build rules, and Valgrind test registration are not visible in this chunk, so the consumer that validates stdout remains unresolved here.
