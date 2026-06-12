# Chunk Research: chunk_f8faef1dbbf4_0002

Source path: `sources/valgrind/none/tests/arm64/fp_and_simd.c`  
Line range: 6042-8221

## Scope

This chunk covers the final portion of `main()` for the AArch64 FP/SIMD instruction test executable, followed by two large comment-only instruction inventories. The executable code runs from lines 6042-6881; lines 6884-8221 are documentation comments that list covered instructions alphabetically and by lane/configuration grouping.

The line range begins inside an existing `main(void)` body, so initialization and earlier FP/integer test calls are outside this chunk.

## APIs And Entry Points

- `main(void)` continues from an earlier chunk and returns `0` at line 6880.
- The chunk invokes many generated `static void test_* (LaneTy ty)` helpers. They are not defined in this range; they are generated earlier in the file through macros from `simd.h`, especially `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_UNARY_TEST`, and `GEN_SHIFT_TEST`.
- The visible argument API is the `LaneTy` enum from `simd.h`: `TyD`, `TyS`, `TyH`, and `TyB` select the random input lane width for each generated test.
- The tests named in this chunk correspond to concrete AArch64 scalar/vector SIMD instructions, for example `test_sqrshrn_s_d_1(TyD)`, `test_sqshl_2d_2d_63(TyD)`, `test_tbl_16b_4reg(TyB)`, and `test_zip2_8b_8b_8b(TyB)`.
- No new functions, structs, typedefs, macros, or exported symbols are declared in this chunk.

## Executable Control Flow

The executable portion is a straight-line test driver. Every call is guarded by `if (1)`, so all listed tests are always executed unless a developer manually changes a guard.

Major call groups:

- Lines 6042-6095: scalar saturating narrowing and signed-to-unsigned narrowing shifts: `sqrshrn`, `uqrshrn`, `sqshrn`, `uqshrn`, `sqrshrun`, and `sqshrun`, with representative immediates for D-to-S, S-to-H, and H-to-B forms.
- Lines 6097-6210: vector `{2}` and non-`{2}` forms of the same narrowing families, covering 2D-to-2S/4S, 4S-to-4H/8H, and 8H-to-8B/16B cases.
- Lines 6212-6326: immediate saturating shift-left families `sqshl`, `uqshl`, and `sqshlu`, first scalar and then vector, with boundary or near-boundary immediates such as 0, 32, 63 for D lanes and 0, 7 for B lanes.
- Lines 6328-6361: saturating narrowing conversion families `sqxtn`, `uqxtn`, and `sqxtun`, scalar and vector `{2}` variants.
- Lines 6363-6376: signed/unsigned rounded halving add, `srhadd` and `urhadd`, over S/H/B vector lane shapes.
- Lines 6378-6398: register-controlled signed/unsigned shifts, `sshl` and `ushl`, scalar D and vector lane forms.
- Lines 6400-6472: immediate plain left/right shifts, `shl`, `sshr`, and `ushr`, scalar and vector forms.
- Lines 6474-6526: shift-right-and-accumulate, `ssra` and `usra`, scalar and vector forms.
- Lines 6528-6602: rounded register/immediate shift-right forms, `srshl`, `urshl`, `srshr`, and `urshr`.
- Lines 6604-6656: rounded shift-right-and-accumulate, `srsra` and `ursra`.
- Lines 6658-6695: widening shift-left-long forms, `sshll`, `sshll2`, `ushll`, and `ushll2`.
- Lines 6697-6723: signed/unsigned saturating add with mixed signedness, `suqadd` and `usqadd`, scalar and vector forms.
- Lines 6725-6749: table lookup and extension, `tbl` and `tbx`, with one to four table registers for 8B and 16B forms.
- Lines 6751-6766: transpose instructions `trn1` and `trn2`.
- Lines 6768-6773: unsigned reciprocal estimate helpers `urecpe` and `ursqrte`.
- Lines 6775-6806: unpack/zip permutation instructions `uzp1`, `uzp2`, `zip1`, and `zip2`.
- Lines 6808-6814: plain narrowing `xtn` and `xtn2`.
- Lines 6816-6878: memory instruction families are listed as comments only; actual SIMD/FP memory tests are explicitly delegated to `none/tests/arm64/memory.c`.
- Lines 6880-6881: `main()` returns success and closes.

There are no loops, branches based on runtime state, error exits, or local variables visible in this chunk. Looping occurs inside the generated test helpers.

## State And Data Flow

The chunk itself maintains no local state beyond continuing `main()`'s call sequence. State is created inside each generated helper:

- Helpers allocate local `V128 block[]` arrays.
- Helpers initialize blocks with `memset(..., 0x55, ...)`, randomize inputs with `randV128`, execute inline AArch64 assembly, store the destination vector/register state back into the block, read `fpsr`, and print hex-formatted input/result state with `showV128`.
- `LaneTy` arguments control how `randV128` fills data. For example, D-lane tests pass `TyD`, S-lane tests pass `TyS`, H-lane tests pass `TyH`, and B-lane tests pass `TyB`.
- FPSR is not directly referenced by this chunk, but the generated macros reset and capture it around instruction execution. Saturating integer SIMD instructions may also affect FPSR/QC-related state depending on the instruction and macro behavior.

The comment blocks from lines 6884-8221 have no runtime state. They duplicate the instruction coverage in two forms:

- Lines 6884-7583: alphabetical instruction inventory.
- Lines 7586-8221: grouped inventory split into `FP`, `CONV`, `INT`, and `MEM` sections.

## Dependencies

- `simd.h` provides `LaneTy`, `V128`, `ITERS`, `randV128`, `randULong`, `showV128`, and the macro generators that define the `test_*` functions called here.
- Standard headers used by the file, visible from earlier context, include `stdio.h`, `assert.h`, and `string.h`.
- The C compiler and assembler must accept AArch64 NEON/FP inline assembly mnemonics used by the generated helpers.
- The runtime environment must be AArch64-capable or a compatible Valgrind/VEX test environment that can execute these instructions.
- The correctness oracle is textual output: each helper prints the instruction mnemonic, input bytes, output bytes, and FPSR mask. Valgrind tests generally compare this against expected `.stdout.exp` files outside this chunk.
- Memory instruction test coverage is explicitly external: this file does not execute the memory tests listed at lines 6816-6878 and 8160-8221; those live in `none/tests/arm64/memory.c`.

## Risks And Fragility

- The executable section is extremely repetitive. It is easy for a single missing call, wrong lane type, wrong immediate, or mismatched test name to leave an instruction encoding untested while the comments still claim coverage.
- Because every call is guarded by `if (1)`, the guards provide manual disable points but no real runtime selection. Any accidental change to `if (0)` would silently remove coverage.
- The chunk starts mid-`main`, so this research cannot confirm whether earlier setup, seeding, output normalization, or preceding test ordering imposes assumptions on these calls.
- Generated helper behavior is outside the chunk. A bug in `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_UNARY_TEST`, or `GEN_SHIFT_TEST` would affect large portions of this call list uniformly.
- Some instruction descriptions in the comment inventories appear typo-prone, for example `addv ... 18b` where `8b` may have been intended. Since the comments are not executable, such typos can mislead future coverage audits without failing the test.
- Test output order is part of the observable contract. Reordering calls or adding/removing lines can break expected-output comparisons even if the assembly behavior remains correct.
- The table lookup/extension tests use generated helper bodies with multiple vector registers and scratch register assumptions from earlier definitions. The visible call list alone cannot prove all clobbers are complete.

## Unresolved Cross-Chunk References

- The beginning of `main()` and all earlier call groups are outside this range. Whole-file research must merge this chunk with prior chunks to describe complete program ordering.
- Definitions of the called `test_*` helpers are outside this range, mostly generated before `main()` by macro invocations. This chunk only observes call sites.
- `simd.h` macro implementations and helper functions such as `randV128`, `randUChar`, `halfToSingleFPAsInt`, and `showV128` are external to this source chunk.
- Expected-output files, build rules, and Valgrind test harness integration are outside this chunk.
- The memory test handoff references `none/tests/arm64/memory.c`; the actual `ld*`/`st*` SIMD/FP memory coverage is not visible here.
