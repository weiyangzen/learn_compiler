# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse41_x86-64_unix.S

## Purpose
This file provides the Unix x86-64 assembly implementation of the BLAKE3 SSE4.1 backend. It exports hash-many, in-place compression, and XOF compression entry points for ELF and Mach-O style builds, using SSE4.1 instructions directly and adding a few platform-facing assembly details such as GNU-stack metadata and optional CET landing pads.

## Important APIs and Data Structures
The exported interface is `blake3_hash_many_sse41`, `_blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, `_blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`, and `_blake3_compress_xof_sse41`. The file-local constants in `.rodata` or `.static_data` are `BLAKE3_IV`, byte-shuffle masks `ROT16` and `ROT8`, counter helpers `ADD0` and `ADD1`, broadcast IV vectors `BLAKE3_IV_0` through `BLAKE3_IV_3`, `BLAKE3_BLOCK_LEN`, and `CMP_MSB_MASK`.

The main state lives in XMM registers. The hash-many routine uses stack storage for transposed message chunks, counter vectors, and temporary state during two-lane and one-lane tails. Because the file targets SSE4.1, it can use `pshufb`, `pinsrd`, `blendvps`, and `pblendw` instead of the mask-emulation sequences used by the SSE2 assembly backends.

## Control Flow
`blake3_hash_many_sse41` starts with a SysV-style prologue, optional `_CET_ENDBR`, stack alignment, and vectorized counter setup. The fast path processes four inputs at a time: it loads four input pointers, transposes each 64-byte block into lane-major vectors, performs seven rounds of BLAKE3 mixing, stores four outputs, and advances the input array and output pointer. When fewer than four inputs remain, control falls into a two-input tail and then a one-input tail, both implemented inline rather than by calling helper functions.

The two-input tail constructs lane-packed counter and block-length vectors with `pinsrd`, runs a paired compression loop across both inputs, writes two outputs, and then updates the cached counter vectors with `blendvps`. The one-input tail compresses a single remaining input using a reduced state packing. `blake3_compress_in_place_sse41` and `blake3_compress_xof_sse41` are separate straight-line routines that load one chaining value and one message block, execute the seven-round schedule with `pshufb` rotations and `pblendw` message permutations, and write either 32-byte or 64-byte results.

## Dependencies
This source depends on GNU-style assembly syntax and the Unix x86-64 ABI. It contains conditional assembly for Linux ELF (`.note.GNU-stack`), optional CET support through `<cet.h>` and `_CET_ENDBR`, and an Apple-specific switch from `.section .text`/`.rodata` to `.text`/`.static_data`. Algorithmically it depends on SSE4.1 instructions and on the embedded BLAKE3 constants.

The code is self-contained assembly and has no C headers beyond the optional CET include processed by the assembler preprocessor. It implicitly depends on caller prototypes that match the register assignments used in the routines and on build logic that selects this file only when SSE4.1 is available.

## Integration Points
The exported symbol set is the main integration surface. Based on naming and behavior, `blake3_hash_many_sse41` is meant to serve the same upper-layer interface as the intrinsic C implementation and the Windows assembly variant, but tuned for Unix-like toolchains and ABIs. `blake3_compress_in_place_sse41` and `blake3_compress_xof_sse41` integrate with lower-level update and XOF paths that need direct access to the compression primitive.

This file also bridges platform differences inside the same backend family. The Apple section handling and CET hooks show that the same logical algorithm is expected to build across multiple Unix-like environments with minimal source changes.

## Risks
The inline tail handling is complex and duplicates logic across four-lane, two-lane, one-lane, in-place, and XOF paths. Any semantic fix would have to be applied consistently. The SysV register-based argument decoding is encoded directly in offsets like `[rbp+0x50]` and `[rbp+0x38]` for stack-passed arguments after the sixth parameter, so prototype drift would be dangerous.

SSE4.1 features simplify the code compared with SSE2, but they also make CPU-feature gating mandatory. A wrong dispatcher decision would fail at runtime on unsupported hardware. The file’s counter-update logic for leftover lanes uses `blendvps` with a mask derived from `increment_counter`; that is compact but non-obvious, so it deserves careful review when changing counter semantics. CET and Apple section-conditionals are also build-fragile if assembler preprocessing changes.

## Test and Build Signals
Strong build signals include the GNU-stack note for Linux, the conditional CET include and `_CET_ENDBR`, Apple-specific section names, and reliance on SSE4.1 instructions such as `pshufb`, `pinsrd`, `pblendw`, and `blendvps`. The shared exported symbol names with the intrinsic C file and Windows SSE4.1 backend indicate a common integration contract across platforms.

There are no embedded tests. Structural verification cues include the explicit seven-round loops in all three entry points, the existence of dedicated one-block helper routines matching the public C backend surface, and the preserved ABI mechanics in the prologue/epilogue. Full behavioral validation would require external test vectors or cross-backend comparisons that are not present in this file.
