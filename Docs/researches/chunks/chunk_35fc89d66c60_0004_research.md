# Chunk Research: chunk_35fc89d66c60_0004

Source: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 7881-10782

## Scope

This chunk is the final part of the oversized ARM64 integer instruction test source. It begins inside the large `TEST_BFM`-guarded 32-bit bitfield-move test block, continues through later instruction families in `test_arith()`, closes `test_arith()`, and defines `main()`.

The code is mostly macro-driven inline assembly test cases. Each test emits a formatted line containing the instruction string, destination value, input operands, carry input, and resulting NZCV flags.

## APIs and Entry Points

- `test_arith()` is not declared in this chunk, but lines 7881-10768 are part of its body. It is a `static __attribute__((noinline)) void` function defined earlier in the file.
- `main(void)` is defined at lines 10778-10782. It calls `test_arith()` unconditionally via `if (1) test_arith();` and returns `0`.
- The chunk uses file-level test macros defined before the chunk:
  - `TESTINST2(instruction, RNval, RD, RN, carryin)`
  - `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)`
  - `TESTINST4(instruction, RMval, RNval, RAval, RD, RM, RN, RA, carryin)`
- The chunk defines helper constants and helper macros locally:
  - Lines 9338-9347 define `NN0` through `NN9` for extended-register add/sub test operands.
  - Lines 9747-9755 define `PRE`, `POST`, `TEST_CCMP_X_imm`, and `TEST_CCMN_X_imm`.
  - Lines 9897-9905 define `PRE`, `POST`, `TEST_CCMP_W_imm`, and `TEST_CCMN_W_imm`.
  - Lines 10067-10075 define `PRE`, `POST`, `TEST_CCMP_X_reg`, and `TEST_CCMN_X_reg`.
  - Lines 10217-10225 define `PRE`, `POST`, `TEST_CCMP_W_reg`, and `TEST_CCMN_W_reg`.

## Instruction Coverage

- Lines 7881-8506: tail of the `TEST_BFM` block for 32-bit `ubfm`, `sbfm`, and `bfm`. The chunk starts mid-sequence, around `w3,w4,#30,#1`, and continues through high immediate combinations including `#31,#31`. Each test first copies `x5` to `x3`, then executes the 32-bit bitfield operation into `w3`; this preserves a visible prior destination for `bfm` merge semantics while also exposing 32-bit destination zeroing behavior.
- Lines 8508-8575: `EXTR(64)` test cases. These use `extr x3, x4, x5, #imm` with representative 64-bit source pairs and immediate shifts from low values through boundary values such as `#63`.
- Lines 8577-8644: `EXTR(32)` test cases. These mirror the extract coverage for `w3,w4,w5`, including 32-bit boundary immediates.
- Lines 8646-8715: 64-bit register add/sub family: `add`, `adds`, `sub`, and `subs` with plain, `lsl`, `lsr`, and `asr` shifted-register forms.
- Lines 8717-8786: 32-bit register add/sub family with the same shifted-register coverage using `w21,w22,w23`.
- Lines 8788-8958: 64-bit logical register operations: `and`, `orr`, `eor`, `ands`, and bic/orn/eon/bics-style variants with shifted register forms.
- Lines 8960-9130: 32-bit logical register operations with comparable coverage.
- Lines 9132-9142: `umulh` and `smulh` high-half multiplication on 64-bit operands.
- Lines 9144-9190: `madd` and `msub` for both `x` and `w` forms, using `TESTINST4` to include the accumulate/subtract operand.
- Lines 9192-9334: conditional select family for 64-bit and 32-bit operands: `csel`, `csinc`, `csinv`, and `csneg` after `cmp`, across conditions including `eq`, `ne`, `cc`, `cs`, `mi`, `pl`, `vc`, and `vs`.
- Lines 9336-9743: extended-register add/sub tests. The 64-bit block uses `add/adds/sub/subs x21,x22,{w23|x23},<extend> #0..#4` across `uxtb`, `uxth`, `uxtw`, `uxtx`, `sxtb`, `sxth`, `sxtw`, and `sxtx`. The 32-bit block then exercises `w21,w22,w23` forms with supported extends and shifts.
- Lines 9745-10063: conditional compare and conditional compare negative with immediate operand forms, first 64-bit then 32-bit. The tests write an initial NZCV pattern, execute `ccmp` or `ccmn`, then read back NZCV into `x23`.
- Lines 10065-10383: conditional compare and conditional compare negative with register operand forms, first 64-bit then 32-bit. These reuse the same NZCV setup/readback strategy as the immediate form.
- Lines 10385-10427: byte/bit reversal operations: `rev`, `rbit`, `rev16`, and `rev32`, covering 64-bit and relevant 32-bit forms.
- Lines 10429-10439: `clz` for `x` and `w` operands with all-ones, zero, and mixed values.
- Lines 10441-10526: `cls` for `x` and `w` operands, including sign-boundary patterns, all-ones, all-zero, low-nibble values, and mixed values.
- Lines 10530-10612: variable shifts and rotates: `lslv`, `lsrv`, `asrv`, and `rorv` for 64-bit and 32-bit operands. The `rorv` cases explicitly probe rotation counts around modulo boundaries: `0`, `1`, `2`, `61`-`65` for 64-bit and `0`, `1`, `2`, `29`-`33` for 32-bit.
- Lines 10614-10728: signed and unsigned divide for 64-bit and 32-bit forms. Tests include random large values, positive/negative division around non-even quotients, division by zero, zero divided by zero, negative divided by zero, and signed overflow edge cases such as minimum integer divided by `-1`.
- Lines 10730-10766: long multiply-add/subtract operations: `umaddl`, `smaddl`, `umsubl`, and `smsubl`, each using two 32-bit inputs and a 64-bit accumulator into an `x` destination.

## Control Flow

The control flow is straight-line inside `test_arith()`. Instruction-family headings are printed with `printf`, then a series of macro invocations expands to inline assembly and output formatting. There are no loops or runtime branches in the chunk except:

- The preprocessor-controlled tail of `#if TEST_BFM`, which was opened before this chunk and closed inside it near the transition to `EXTR`.
- The trivial `if (1)` in `main()`, which always calls `test_arith()`.

The CCMP/CCMN helper macros embed multiple instructions in a single test string:

1. `msr nzcv,x24` initializes NZCV from the macro-provided value.
2. `ccmp` or `ccmn` executes conditionally.
3. `mrs x23,nzcv` captures the final flags as the tested destination.

## State and Data Flow

- General-purpose register state is set by the test macros before each instruction:
  - `TESTINST2` initializes one input register and reads one destination.
  - `TESTINST3` initializes two input registers and reads one destination.
  - `TESTINST4` initializes three input registers and reads one destination.
- NZCV state is explicitly initialized by each macro from the `carryin` argument. Most tests in this chunk use `carryin` value `0`.
- CCMP/CCMN tests override the usual carry-in-only setup by embedding `msr nzcv,x24` in the instruction string and passing `(initial_nzcv << 28)` as an operand. They then read final NZCV into `x23`, which becomes the reported destination.
- Register aliases in the instruction strings intentionally mix `x` and `w` names. For 32-bit operations, the surrounding macro still often passes `x` register clobbers and prints 64-bit values, letting the output expose architectural zero-extension behavior from writes to `w` registers.
- `bfm` tests use `mov x3, x5` before the tested instruction, so destination-before-operation state is part of the test input. This is important because bitfield insert/merge depends on the old destination value.

## Dependencies

- The chunk depends on the earlier file header for includes, typedefs, and all `TESTINST*` macro definitions.
- It depends on an AArch64 assembler/compiler accepting the embedded instruction mnemonics and register syntax.
- The intended build path uses `aarch64-linux-gnu-gcc -Wall -g -O0`, with `TEST_BFM` optionally set to `0` or `1`.
- Runtime behavior depends on an ARM64 execution environment or emulator capable of executing system flag accesses (`msr nzcv`, `mrs nzcv`) and all tested integer instructions.
- Output shape depends on `printf` calls in the macros and on `stdio`.

## Risks and Edge Cases

- The chunk starts inside a huge generated `TEST_BFM` sequence. Any reader or tool slicing only this chunk will not see the opening `#if TEST_BFM` or the earlier `UBFM(32)/SBFM(32)/BFM(32)` headings.
- Compile time and output size are intentionally large when `TEST_BFM=1`; the file header warns that these bitfield tests are expensive.
- The repeated `#define PRE` and `#define POST` blocks are textually reused for several CCMP/CCMN sections without local `#undef`. They appear intended to be identical, but macro redefinition diagnostics depend on preprocessor behavior and exact replacement-list equivalence.
- Inline assembly uses fixed architectural register names in clobbers. Any change to register names, operand ordering, or clobber lists can silently invalidate tests or make the compiler allocate conflicting registers.
- Some test operands use negative integer constants and unsigned hex constants in macro arguments. The printed values cast to `ULong`, while the assembler receives compiler register operands; preserving intended 32-bit versus 64-bit interpretation is essential.
- Division cases intentionally include divide-by-zero and signed overflow edge cases. ARM64 integer divide defines these results architecturally, so these are valid instruction tests, not C arithmetic operations.

## Unresolved Cross-Chunk References

- Definition of `test_arith()` begins before line 7881, so this chunk only shows its tail and closing brace.
- `TESTINST1` through `TESTINST4` are defined before the chunk and must be consulted to fully understand output formatting, register initialization, NZCV handling, and clobbers.
- The opening of the `TEST_BFM` preprocessor block and most of the 64-bit and 32-bit bitfield generated cases are before this chunk.
- The exact generated coverage strategy for immediate combinations in the BFM/UBFM/SBFM sections is not fully visible from this tail slice alone.
- No final per-file merged report is written here.
