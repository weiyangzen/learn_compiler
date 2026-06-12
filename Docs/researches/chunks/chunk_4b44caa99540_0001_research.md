# Chunk Research: chunk_4b44caa99540_0001

Source path: `sources/nasm/test/avx512f.asm`
Line range: 1-1767

## Scope

This chunk is the opening 1,767 lines of a 7,000-line NASM AVX-512F encoding test. It contains the test metadata, the local `testcase` macro, `bits 64`, and the first 1,745 `testcase` invocations. The body is generated-style data: each testcase pairs an expected byte sequence with one Intel-syntax NASM instruction form.

The file header says the testcases were taken from the GNU binutils GAS AVX-512F Intel-syntax test and converted for the NASM test suite with `gas2nasm.py`.

## APIs And Interfaces

- `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` is NASM test-suite metadata. It identifies the test name, assembler arguments, and expected artifacts.
- `%macro testcase 2` is the only local API in this chunk. It accepts two arguments:
  - `%1`: a brace-wrapped byte list, emitted as `db %1` only when `BIN` is defined.
  - `%2`: a brace-wrapped source instruction, assembled only when `SRC` is defined.
- `bits 64` fixes all subsequent instruction encoding to 64-bit mode.
- The consumer-facing surface is therefore the macro call format:
  - `testcase { expected bytes }, { instruction }`
  - Under `-DSRC`, the NASM instruction stream is assembled.
  - Under `-DBIN`, the golden bytes are emitted directly.

## Instruction Coverage In This Chunk

The chunk begins with vector add and alignment/blend/broadcast forms, then spends most of the range on floating-point compare encodings.

Covered families include:

- Add: `vaddpd`, `vaddps`, `vaddsd`, `vaddss`.
- Alignment/blend: `valignd`, `vblendmpd`, `vblendmps`.
- Broadcast: `vbroadcastf32x4`, `vbroadcastf64x4`, `vbroadcasti32x4`, `vbroadcasti64x4`, `vbroadcastsd`, `vbroadcastss`.
- Packed compare double/single: generic immediate forms `vcmppd`, `vcmpps`, plus aliases such as `vcmpeq*`, `vcmplt*`, `vcmple*`, `vcmpunord*`, `vcmpneq*`, `vcmpnlt*`, `vcmpnle*`, `vcmpord*`, `vcmpnge*`, `vcmpngt*`, `vcmpfalse*`, `vcmpge*`, `vcmpgt*`, and `vcmptrue*`.
- Scalar double compare: `vcmpsd` and aliases through the start of `vcmple_oqsd`.

The packed compare aliases are represented for both `pd` and `ps` element types, including ordered/unordered and signaling/quiet predicate suffix variants such as `_oq`, `_os`, `_uq`, `_us`, `_spd`, and `_sps`.

## Control Flow

There is no runtime branch or executable control-flow graph in the usual program sense. Assembly-time control flow is entirely preprocessor-driven:

1. NASM reads the test-suite metadata comments.
2. NASM defines `testcase`.
3. `bits 64` selects x86-64 encoding mode.
4. Each `testcase` invocation expands independently.
5. If `BIN` is defined, macro expansion emits the expected bytes via `db`.
6. If `SRC` is defined, macro expansion emits the instruction operand text.

The test harness can compare assembly output generated from `SRC` against direct byte output generated from `BIN`. This chunk itself does not define labels, jumps, symbols, or data dependencies between testcases.

## State And Data

State is limited to assembler/preprocessor state:

- Macro state: `testcase` remains defined after line 18 and is used by all cases in this chunk.
- Mode state: `bits 64` affects every testcase from line 23 onward.
- Conditional state: `BIN` and `SRC` decide whether bytes, source, or both are emitted.

The testcase data exercises:

- EVEX high registers: mostly `zmm30`, `zmm29`, `zmm28`, `xmm30`, `xmm29`, `xmm28`, mask registers `k5` and `k7`.
- Writemask and zeroing forms: e.g. `{k7}` and `{k7}{z}`.
- Rounding and exception suppression forms: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Full vector memory operands: `ZWORD`, `YWORD`, `OWORD`, `QWORD`, and `DWORD`.
- EVEX broadcast memory operands: `{1to8}` and `{1to16}`.
- Addressing modes: `[rcx]`, `[rax+r14*8+0x123]`, and compressed-displacement boundary cases around `[rdx+...]` and `[rdx-...]`.

The displacement cases are deliberate boundary tests for EVEX compressed displacement versus full displacement encodings. Examples in this chunk include:

- 64-byte vector displacements: `+0x1fc0`, `+0x2000`, `-0x2000`, `-0x2040`.
- 8-byte broadcast/scalar displacements: `+0x3f8`, `+0x400`, `-0x400`, `-0x408`.
- 4-byte broadcast/scalar displacements: `+0x1fc`, `+0x200`, `-0x200`, `-0x204`.
- 16-byte and 32-byte broadcast source displacements: `+0x7f0`/`+0x800` and `+0xfe0`/`+0x1000`, with matching negative limits.

## Dependencies

- NASM syntax and preprocessor semantics are required for `%macro`, `%ifdef`, `db`, and the AVX-512 operand syntax.
- The test depends on NASM's AVX-512F encoder recognizing Intel-syntax instructions, EVEX prefixes, mask registers, SAE/rounding modifiers, memory broadcast modifiers, and size keywords such as `ZWORD`.
- The expected byte sequences depend on the external source test from GNU binutils GAS, as noted in the file header, but no external file is included at assembly time.
- The surrounding NASM test harness interprets the `;Testname=...` metadata and likely runs the source and binary variants for comparison.

## Risks And Edge Cases

- The same mnemonic/predicate forms are intentionally repeated in contiguous blocks. For example, packed compare aliases such as `vcmpeqpd`, `vcmpltpd`, and related forms appear in duplicated groups with identical bytes. This may be testing alias handling or may reflect generated duplication from the source conversion; a maintainer should avoid deduplicating without understanding the harness expectations.
- The macro can emit both bytes and instructions if both `BIN` and `SRC` are defined. The listed metadata uses `-DSRC`; binary golden generation presumably happens in a separate harness mode.
- The range contains many compressed displacement boundary cases. Off-by-one changes in displacement scaling, memory-size inference, or broadcast element size would silently alter the expected EVEX encoding.
- Scalar compare forms in this chunk require a writemask on many aliases, e.g. `k5{k7}` with `xmm29,xmm28` or memory operands. Their semantics differ from packed forms even though the same opcode family is used.
- The source uses high-numbered vector registers and extended addressing through `r14`, which specifically exercises EVEX prefix extension bits. Simplifying registers would reduce coverage.
- Because this is generated-style assembly, formatting and operand spelling are part of the test surface. Changes to case, size keywords, suffix aliases, or modifier placement can affect parser coverage even when the instruction semantics look equivalent.

## Unresolved Cross-Chunk References

- This line range ends in the middle of the scalar-double compare alias matrix. Line 1767 covers `vcmple_oqsd k5{k7},xmm29,QWORD [rax+r14*8+0x123]`; subsequent same-family forms beginning at line 1768 continue the remaining displacement cases for `vcmple_oqsd` and then proceed into later scalar compare predicates.
- The macro definition and `bits 64` mode established here remain active for all later chunks of `sources/nasm/test/avx512f.asm`.
- Later chunks are needed to complete the full AVX-512F instruction coverage and to see whether the file introduces any additional macros, labels, metadata conventions, or cleanup after this opening generated corpus.
