# Chunk Research: chunk_a10018dcabcd_0002

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 1768-3515

## Scope

This chunk is a contiguous slice of NASM's AVX-512F assembler regression fixture. The file is sourced from the binutils GAS AVX-512F Intel-syntax testcase and converted for NASM. The visible range is entirely `testcase` macro invocations: each row pairs an expected machine-code byte sequence with one AVX-512F assembly instruction spelling.

The range begins near the end of scalar double-precision compare predicate coverage, continues through scalar single-precision compare predicates, compare/unordered instructions, compression/expansion, conversions, divide instructions, extract instructions, and a large group of FMA/FMSUB/FNMADD/FNMSUB instruction forms. It ends mid-family at `vfnmsub132ps`; the remainder of that mnemonic group continues in the next chunk.

## APIs And Data Defined

- The chunk does not define new macros, labels, functions, sections, or externally visible symbols.
- The active API surface is the file-level `testcase` macro defined earlier in the file. In `BIN` mode it emits the first argument with `db`; in `SRC` mode it assembles the second argument as source. Every line in this chunk is data consumed by that macro.
- Each testcase has the shape `testcase { bytes }, { instruction }`. The bytes are the expected EVEX/VEX-style encoding, and the instruction is the NASM syntax that must assemble to those bytes.
- The chunk uses 64-bit mode inherited from the file prologue, so addressing forms and register names are interpreted as x86-64.

Visible instruction families include:

- Scalar double compare suffixes from `vcmple_oqsd` through `vcmptrue_ussd` at lines 1768-1875.
- Scalar single compare forms from generic immediate `vcmpss` through named predicates such as `vcmpeqss`, `vcmpltss`, `vcmpunordss`, `vcmpfalsess`, `vcmptruess`, and their ordered/unordered quiet/signaling aliases at lines 1876-2253.
- `vcomisd` and `vcomiss` register, SAE, and memory operand encodings at lines 2254-2269.
- `vcompresspd` and `vcompressps` store and register forms, including writemask and zeroing forms at lines 2270-2289.
- Conversion instructions at lines 2290-2628, including `vcvtdq2pd`, `vcvtdq2ps`, `vcvtpd2dq`, `vcvtpd2ps`, `vcvtpd2udq`, `vcvtph2ps`, `vcvtps2dq`, `vcvtps2pd`, `vcvtps2ph`, `vcvtps2udq`, `vcvtsd2si`, `vcvtsd2ss`, `vcvtsi2sd`, `vcvtsi2ss`, `vcvtss2sd`, `vcvtss2si`, truncating forms, and unsigned conversion forms.
- Floating divide instructions `vdivpd`, `vdivps`, `vdivsd`, and `vdivss` at lines 2629-2688.
- Expand/extract operations `vexpandpd`, `vexpandps`, `vextractf32x4`, `vextractf64x4`, `vextracti32x4`, `vextracti64x4`, and `vextractps` at lines 2689-2731.
- Fused multiply-add/subtract families at lines 2732-3515, covering `vfmadd132/213/231*`, `vfmaddsub132/213/231*`, `vfmsub132/213/231*`, `vfmsubadd132/213/231*`, `vfnmadd132/213/231*`, and the beginning of `vfnmsub132*`.

Operand and encoding patterns covered in this chunk include:

- High-numbered vector registers such as `xmm29`, `xmm30`, `ymm29`, `ymm30`, `zmm29`, and `zmm30`, stressing EVEX high-register extension bits.
- Opmask operands `{k7}`, destination writemasks such as `k5{k7}`, and zeroing forms `{z}`.
- SAE and rounding controls: `{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, and `{rz-sae}`.
- Broadcast memory operands such as `DWORD [rcx]{1to16}`, `QWORD [rcx]{1to8}`, and related displaced forms.
- Memory addressing forms using `[rcx]`, `[rax+r14*8+0x123]`, positive short displacements, positive 32-bit displacements, negative short displacements, and negative 32-bit displacements.
- Immediate operands for compare predicates, extract lanes, and `vcvtps2ph`, including representative values `0xab` and `0x7b`.

## Control Flow

There is no runtime branching or procedural control flow inside this chunk. Assembly output is driven by NASM preprocessing:

1. The harness assembles the file with either `-DSRC`, `-DBIN`, or both depending on the test mode.
2. For each `testcase`, the macro either emits the literal expected bytes with `db` or asks NASM to assemble the instruction operand.
3. The test harness compares the output bytes or validates that NASM accepts and encodes the source spelling as expected.

The effective flow is linear and order-preserving. Later testcases do not depend on earlier testcases for labels or state; the only shared state is the global 64-bit mode and the macro definition established before this chunk.

## State And Data Effects

- In `BIN` mode, each testcase appends bytes to the output binary. This chunk contributes a long contiguous byte stream for the visible AVX-512F instruction encodings.
- In `SRC` mode, each testcase contributes an actual instruction to the assembled output. There are no labels, relocations, or data references that introduce link-time state.
- The chunk does not mutate assembler variables, define symbols, switch sections, or alter mode.
- The test data is intentionally repetitive. Repeated blocks exercise the same mnemonic across register, memory, masked, zeroing, SAE/rounding, broadcast, immediate, and displacement-size variants.
- Displacement boundary cases are a significant part of the data: examples such as `+0x1fc` versus `+0x200`, `+0x3f8` versus `+0x400`, `+0x1fc0` versus `+0x2000`, and their negative counterparts test compressed displacement scaling and promotion to full displacement encodings.

## Dependencies

- The file-level `testcase` macro and `bits 64` directive are defined before this range and are required for all lines here.
- NASM's parser and encoder for AVX-512F Intel syntax must understand EVEX prefix construction, high vector registers, opmask syntax, zeroing, rounding/SAE modifiers, memory broadcasts, scaled-index addressing, and compressed displacement rules.
- The test originates from binutils GAS coverage, so the expected byte sequences depend on parity with the upstream GAS testcase as converted by `gas2nasm.py`.
- The surrounding NASM test harness reads the `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` metadata near the top of the file.
- The expected encodings are meaningful only in the context of the x86-64 backend and the AVX-512F instruction table definitions elsewhere in NASM.

## Risks And Invariants

- Byte/instruction pairs must remain exactly aligned. A single changed byte, register number, mask, rounding modifier, immediate, memory size, or displacement can make the regression test either fail incorrectly or stop covering the intended encoder path.
- The fixture depends on exact compressed-displacement behavior. The paired boundary forms around powers of two are easy to mis-edit because the source displacements are scaled by operand width or broadcast element size.
- Several named compare predicates map to immediate predicate bytes. Accidental aliasing or suffix changes can still assemble but verify the wrong predicate encoding.
- Register choices are deliberate. High registers such as `zmm30` and index register `r14` test EVEX prefix extension bits, not just ordinary operand selection.
- Mask and zeroing forms must be preserved separately. For instructions such as `vcompress*`, `vexpand*`, conversion, divide, and FMA families, `{k7}` and `{k7}{z}` encode different EVEX bits and have different acceptance rules.
- The chunk is not standalone assembly. It relies on macro definitions and mode from earlier lines and ends before completing the `vfnmsub132ps` memory-displacement variants.
- Because this file is generated or converted from another assembler's test, hand edits risk drifting from the upstream source unless regenerated consistently.

## Unresolved Cross-Chunk References

- Lines before 1768 contain the macro definition, file metadata, 64-bit mode selection, earlier AVX-512F arithmetic and compare coverage, and the beginning of the scalar double compare family that this chunk continues.
- Lines after 3515 contain the remainder of `vfnmsub132ps` beginning with displaced memory operands at line 3516, then additional `vfnmsub*` and later AVX-512F instruction families.
- The final per-file report must merge this chunk with neighboring chunks to describe the complete `avx512f.asm` fixture and its total instruction-family coverage.
- The actual encoder implementation, opcode tables, and Travis/NASM test runner logic are outside this source chunk; this range only supplies input and expected byte data for those components.
