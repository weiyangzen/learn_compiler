# Chunk Research: chunk_5980c973d0b7_0001

Source path: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 1-2802

## Scope

This chunk is the opening slice of Valgrind's AArch64 integer instruction test source. It defines the local C types, inline-assembly test macros, constant bit patterns, and starts the large `test_arith(void)` routine. The requested range covers initial ad-hoc arithmetic tests, immediate arithmetic/logical/move-wide instruction tests, and the beginning of the optional generated `TEST_BFM` bitfield-move matrix.

The range is not a complete C translation unit and not even a complete function. `test_arith` starts at line 151 and remains open past line 2802; the `#if TEST_BFM` block starts at line 541 and also remains open past this chunk. The chunk ends mid-sequence while testing 64-bit `ubfm`, `sbfm`, and `bfm` with `immr=42, imms=3`.

## APIs And Data Defined

- `TEST_BFM` is a compile-time switch. If not supplied by the build, this file defaults it to `1`, enabling the very large bitfield-move test block.
- Includes standard C headers: `stdio.h` for output, `malloc.h` for `memalign` used later in the file, `string.h` for `memset` used later, and `assert.h` for assertions used later.
- Defines local scalar aliases: `UChar`, `UShort`, `UInt`, `Int`, `Long`, `ULong`, and `Bool`, plus `False`/`True`. `UChar` is redundantly typedefed twice in this chunk.
- Defines four inline-assembly harness macros:
  - `TESTINST1(instruction, RD, carryin)` runs an instruction with only an output register of interest.
  - `TESTINST2(instruction, RNval, RD, RN, carryin)` seeds one input register and records one output.
  - `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` seeds two input registers and records one output.
  - `TESTINST4(instruction, RMval, RNval, RAval, RD, RM, RN, RA, carryin)` seeds three input registers and records one output; it is defined here for later multiply/accumulate-style tests but has no visible test invocation in this chunk.
- Defines constant operand patterns `ALL5s`, `ALLas`, and `ALLfs`.
- Defines `static __attribute__((noinline)) void test_arith(void)`, whose visible body emits text sections and many `TESTINST*` calls.

Visible instruction coverage includes:

- Register arithmetic and flag variants: `add`, `adc`, `adcs`, `sbc`, `sbcs` for both `x` and `w` operand widths.
- Comparisons and condition-code reads: `cmp ... ; cset`, and `cmp ... ; mrs x3, nzcv` for 64-bit and 32-bit comparisons.
- Immediate arithmetic: `add`, `adds`, `sub`, `subs` with 12-bit immediates and `lsl #0`/`lsl #12` forms.
- Logical immediates: `and`, `ands`, `orr`, and `eor` with selected 64-bit and 32-bit bitmask immediates.
- Move-wide instructions: `movz`, `movn`, and a compound `movn` plus multiple `movk` sequence.
- Optional 64-bit bitfield moves under `TEST_BFM`: `ubfm`, `sbfm`, and `bfm` prefixed by `mov x3, x5` so `bfm` can be tested as a destination-preserving insert operation.

## Control Flow

The visible runtime control flow is straight-line test execution inside `test_arith`. There are no loops, branches, helper calls, or data-dependent decisions in this chunk beyond the C preprocessor gate around `TEST_BFM`.

Each `TESTINST*` macro expands to a scoped block that:

1. Creates local `ULong` temporaries for the result, output NZCV value, and input NZCV value.
2. Initializes the architectural carry flag by writing `nzcv` with `msr nzcv,%N`, using bit 29 when `carryin` is true.
3. Moves C operand values into fixed AArch64 registers named by macro arguments.
4. Executes the literal assembly instruction string supplied by the test case.
5. Copies the chosen architectural output register into a compiler-allocated C output register.
6. Reads the post-instruction NZCV state with `mrs`.
7. Prints a deterministic line containing the instruction text, register outputs, input operands, carry-in, the high NZCV bits, and decoded `N`, `Z`, `C`, `V` letters.

The `#if TEST_BFM` block is compile-time control flow. When disabled, the massive generated bitfield tests beginning at line 541 are omitted, making compile/run time smaller. When enabled, execution continues through the visible generated matrix and into later chunks.

## State And Data Effects

- The test mutates real AArch64 architectural state inside inline assembly: general-purpose registers named in macro arguments and the NZCV condition flags.
- The macros declare register clobbers for the named AArch64 registers, `cc`, and `memory`, preventing the compiler from assuming those values or condition codes survive the assembly block.
- Output is written to standard output with `printf`. The file appears to be an oracle-producing test: correctness is judged by comparing printed instruction results and flags against expected output elsewhere in the Valgrind test suite.
- No heap, global, or persistent C data is modified in this chunk. Local variables exist only inside macro expansion blocks.
- `TESTINST3` for `bfm` first runs `mov x3, x5`; this intentionally makes the old destination value part of the tested state, unlike `ubfm`/`sbfm` which overwrite by definition.
- 32-bit `w` instruction forms are tested while the harness prints the 64-bit `x3` register. This captures AArch64's architectural zero-extension behavior for writes to `w` registers.
- NZCV input carry matters for `adc`/`adcs`/`sbc`/`sbcs`; most other visible tests pass carry-in `0` but still print the resulting NZCV state.

## Dependencies

- Requires an AArch64 assembler/compiler that accepts the inline assembly syntax and system-register operations `msr nzcv` and `mrs nzcv`.
- Depends on GNU C extensions: `__attribute__((noinline))`, GNU-style `__asm__ __volatile__`, named clobber strings formed from macro parameters, and `unsigned long long` formatting with `%llx`.
- Depends on the C library for `printf`; included `malloc.h`, `string.h`, and `assert.h` are present for later file regions outside this chunk.
- Depends on the Valgrind test harness outside this source file for compilation flags, architecture selection, expected-output comparison, and likely a `.vgtest`/`.stderr.exp` or `.stdout.exp` companion.
- The macro output format is an implicit API to expected-result files. Changing spacing, register labels, operand ordering, or flag formatting would affect test comparisons even if instruction behavior is unchanged.
- Later chunks provide the end of the `TEST_BFM` block, the end of `test_arith`, additional instruction-family tests, and `main`, which eventually calls `test_arith`.

## Risks And Invariants

- The inline assembly strings are intentionally literal AArch64 instruction cases. Refactoring them into computed strings or changing register names would change what the assembler emits and may invalidate the test.
- `msr nzcv`/`mrs nzcv` may not be accepted or executable in every AArch64 environment. The test assumes user-mode access to NZCV as supported by the target toolchain/runtime.
- The macros rely on clobbering exactly the fixed architectural registers passed as macro arguments. Incorrect clobbers could let the compiler allocate an input/output temporary in a register overwritten by the inline assembly.
- Result printing uses `ULong` and `%016llx`; this assumes `ULong` matches `unsigned long long int` and that the host C ABI formats it as expected.
- The generated `TEST_BFM` section is huge and explicitly documented as slow to compile and run. The default `TEST_BFM=1` gives maximum coverage but can be expensive in automated research or CI contexts.
- The visible `SUB imm12` heading repeats `sub w3` groups where a reader might expect both `x` and `w` non-flag forms. This may be intentional generated/ad-hoc coverage, but whole-file context is needed before treating it as a defect.
- `ADR/ADRP` is marked missing because results are PC-dependent. Re-enabling such tests would require expected-output handling that tolerates address variance.
- The chunk boundary is inside both a preprocessor block and a C function. Syntax-only validation of this requested range as a standalone fragment will fail.
- The final visible `TESTINST3` sequence is incomplete as a logical group; line 2803 continues more `ubfm x3, x4, #42, #3` coverage.

## Unresolved Cross-Chunk References

- `#if TEST_BFM` opened at line 541 is closed later at line 8505, outside this chunk. The complete 64-bit bitfield matrix and any subsequent 32-bit bitfield tests must be reconciled with later chunks.
- `test_arith` closes later at line 10768, outside this chunk. The visible function body cannot be considered complete here.
- `main` is outside this range and later calls `test_arith`; this chunk alone does not show program entry or test ordering relative to any other functions.
- `TESTINST4` is defined here but its actual users are outside this chunk.
- The included `malloc.h`, `string.h`, and `assert.h` dependencies are unused in this range but are likely consumed by later memory/load-store or assertion-based tests.
- Expected output files and Valgrind test metadata are outside the chunk, so the exact oracle for these printed results is not visible here.
- The generated origin of the `TEST_BFM` operand matrix is not visible; the chunk shows fixed test vectors but not how they were produced or selected.
