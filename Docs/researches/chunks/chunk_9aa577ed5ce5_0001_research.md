# Chunk Research: chunk_9aa577ed5ce5_0001

Source path: `sources/valgrind/none/tests/mips32/mips32_dspr2.c`
Line range: 1-4121

## Scope

This chunk contains the file header, global test data, all visible macro-based inline-assembly test harnesses, and the first 3,576 lines of `main`. The chunk ends inside the `SHRLV.PH` test block; the remainder of that block, the rest of `main`, the closing `#endif`, and `return 0` are in a later chunk.

The source is a Valgrind `none/tests/mips32` standalone C test program for MIPS32 DSP ASE revision 2 instructions. It is not a library-style implementation: the "APIs" are preprocessor macros that expand into inline MIPS assembly, run one instruction or a small instruction sequence, and print observed register/DSPControl state.

## APIs And Harnesses

- `mem[]` is a global 16-word unsigned int data fixture used by indexed-load DSP instructions. In this chunk it is defined and resettable, but the visible `main` range does not call the load macros.
- `ppMem(unsigned int* _mem, int _len)` prints memory four words at a time and then restores the first 16 words of `_mem` to the global fixture values. This is a helper for tests that mutate memory, but no visible call appears in this chunk.
- `TESTDSPINST_RD_RT_DSPC` initializes destination and source GPRs, clears DSPControl with `wrdsp $zero, 0x3f`, executes a two-register instruction, reads destination and DSPControl, and prints them.
- `TESTDSPINST_RD_RT_NODSPC` is the same single-source/register-destination pattern without DSPControl capture.
- `TESTDSPINST_RD_RT_RS_NODSPC` hard-wires `$t0/$t1/$t2` for variable-shift style operations and prints output plus RT/RS inputs.
- `TESTDSPINST_RD_RS_RT_DSPC` and `TESTDSPINST_RD_RS_RT_NODSPC` cover three-register GPR operations, with or without DSPControl capture.
- `TESTDSPINST_RS_RT_DSPC` checks instructions whose observable result is DSPControl only.
- `TESTDSPINST_AC_RS_RT_DSPC` and `TESTDSPINST_AC_RS_RT_NODSPC` seed HI/LO accumulator state, execute accumulator operations, then read HI/LO and optionally DSPControl.
- `TESTDSPINST_EXT`, `TESTDSPINST_EXTV`, `TESTDSPINST_INSV`, `TESTDSPINST_MTHLIP`, `TESTDSPINST_PICK`, `TESTDSPINST_RADDU_W_QB`, `TESTDSPINST_RDDSPWRDSP`, `TESTDSPINST_RD_IMM_NODSPC`, `TESTDSPINST_SHILO`, `TESTDSP_SHILOV`, `TESTDSPINST_RD_RT_SA_DSPC`, `TESTDSPINST_RD_RT_SA_NODSPC`, and `TESTDSPINST_RT_RS_SA_NODSPC` are defined here for later or visible instruction families. Some are not exercised before line 4121.
- `TESTDSPINST_LWX`, `TESTDSPINST_LHX`, and `TESTDSPINST_LBUX` use `mem` and have `"memory"` clobbers. They are defined in this chunk but not invoked in the visible line range.

All macro bodies include `.set dspr2`, so the assembler is explicitly put into DSP revision 2 mode for each inline assembly block. Most macros are statement-like blocks, not `do { ... } while (0)` wrappers.

## Control Flow

`main` starts at line 546 and wraps all visible instruction tests in:

```c
#if (__mips==32) && (__mips_isa_rev>=2)
```

When the compile target is not MIPS32 ISA revision 2 or newer, the visible test body is excluded. The closing preprocessor directive is outside this chunk.

Inside the guarded body, control flow is linear. Each `printf("-------- NAME --------\n")` header introduces a sequence of macro invocations for one instruction family. There are no loops in `main`; coverage breadth is created by repeated explicit test vectors. The chunk covers these sections:

- `ABSQ_S.QB`
- `ADDQH.PH`, `ADDQH_R.PH`, `ADDQH.W`, `ADDQH_R.W`
- `ADDU.PH`, `ADDU_S.PH`, `ADDUH.QB`, `ADDUH_R.QB`
- `APPEND`, `BALIGN`
- `CMPGDU.EQ.QB`, `CMPGDU.LT.QB`, `CMPGDU.LE.QB`
- `DPA.W.PH`, `DPAQX_S.W.PH`, `DPAQX_SA.W.PH`, `DPAX.W.PH`
- `DPS.W.PH`, `DPSQX_S.W.PH`, `DPSQX_SA.W.PH`, `DPSX.W.PH`
- `MUL.PH`, `MUL_S.PH`, `MULQ_S.PH`, `MULQ_RS.W`, `MULQ_S.W`, `MULSA.W.PH`
- `PRECR.QB.PH`, `PRECR_SRA.PH.W`, `PRECR_SRA_R.PH.W`
- `PREPEND`
- `SHRA.QB`, `SHRA_R.QB`, `SHRAV.QB`, `SHRAV_R.QB`
- `SHRL.PH`
- beginning of `SHRLV.PH`, ending at a partial macro invocation on line 4121

## State And Data Flow

State is mostly held in architectural registers during each macro expansion:

- GPR inputs are moved from C operands into explicit MIPS registers such as `$t0` through `$t8`.
- Destination registers are often initialized to `0` or `0xdeadbeef` before the instruction under test to make output changes visible.
- DSPControl is cleared with `wrdsp $zero, 0x3f` before tests that care about carry/overflow/saturation/condition bits, then sampled with `rddsp`.
- Accumulator tests seed `$ac0` through `$ac3` via `mthi` and `mtlo`, execute the instruction, then read back HI/LO via `mfhi` and `mflo`.
- The visible `main` does not store expected results or compare against known-good values; it prints observed outputs. Correctness is presumably checked by Valgrind test expected-output files or by external diff harnesses.
- Input values are broad edge-case vectors: zero, all ones, sign-bit patterns, `0x8000/0x7fff` halfword boundaries, repeated byte patterns, saturation-like values, and pseudo-random hex values.

The only persistent C-level mutable state in this chunk is `mem[]`, but none of the visible test sections mutate it. `ppMem` can restore it after memory tests in later chunks.

## Dependencies

- Requires `<stdio.h>` for `printf`.
- Requires a compiler accepting GNU C inline assembly, stringized register names, early-clobber output constraints, explicit MIPS register clobbers, and MIPS DSP ASEr2 mnemonics.
- Requires target macros `__mips` and `__mips_isa_rev` for conditional compilation.
- Requires MIPS assembler support for `.set dspr2`, DSPControl instructions (`wrdsp`, `rddsp`), accumulator registers (`$ac0`-`$ac3`), and DSP instruction mnemonics.
- Runtime behavior depends on MIPS32 DSP ASEr2 hardware or an emulator/Valgrind target implementing those instructions.
- The printed output format is part of the test contract; downstream `.stdout.exp` style files or Valgrind test harnesses likely depend on exact section names and field formatting.

## Risks And Edge Cases

- The macros are not wrapped in `do { ... } while (0)`, so they are safe as standalone statements in this file but fragile if reused inside conditional statements without braces.
- Inline assembly clobbers are manually listed. Missing clobbers or register aliasing mistakes would create compiler-dependent miscompilations, especially because fixed `$t*` registers are used in several macros.
- Some macros pass visible parameters that are only printed, not used by the assembly operand list. For example immediate or shift-size parameters are embedded in the instruction string itself and separately printed for readability.
- `TESTDSP_SHILOV` appears suspicious in this chunk: it moves `LOval` into `$RS` but executes `mtlo $t1, $ac`, while `$t1` is not listed as initialized or clobbered in that macro body. This macro is not invoked in the visible range, but it is a risk for later chunks.
- `ppMem` assumes `_len` is a multiple of 4 and at least 16 when restoring fixture values. Passing a shorter buffer would write past the caller-provided range.
- Several test expressions use signed arithmetic or large constants such as `(1<<31)+1`; depending on compiler diagnostics and integer rules, these can rely on implementation-defined behavior for signed overflow before conversion.
- The chunk boundary cuts a macro invocation: line 4121 is the continuation line for a `TESTDSPINST_RD_RS_RT_NODSPC("shrlv.ph ...")` call that began at line 4120. Interpreting this chunk in isolation is not syntactically complete.

## Unresolved Cross-Chunk References

- The rest of `SHRLV.PH` begins at line 4122 and continues outside this chunk.
- Later sections after line 4121 are needed to finish the instruction coverage and close the guarded `main` body.
- The `#endif` for the MIPS32/DSPR2 guard and `return 0` are outside this chunk.
- Several helper macros defined here are probably used only after line 4121, including memory-load, insert/extract, branch, DSPControl-only, HI/LO transfer, and shift-accumulator harnesses.
- Expected-output files and build/test metadata are not visible in this source chunk; they are required to know which printed values are treated as pass/fail or as regression baselines.
