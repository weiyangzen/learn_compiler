# Chunk Research: chunk_f5a111b7c643_0003

Source path: `sources/nasm/test/avx512f.asm`
Line range: 3516-5263

## Scope And Role

This chunk is a middle slice of NASM's `avx512f` encoding test source. It contains only `testcase` macro invocations, not new macro definitions, labels, data structures, functions, or executable control logic beyond macro expansion. Each visible line pairs a literal expected byte sequence with one AVX-512F Intel-syntax instruction form.

The chunk begins in the middle of the `vfnmsub132ps` test group, at the memory-displacement and broadcast forms, and ends in the middle of the `vpsllvd` group. The visible range contains 1,748 testcase rows. It exercises EVEX encodings for high vector registers (`zmm30`, `zmm29`, `zmm28`), mask registers (`k1`, `k7`), zeroing masks, embedded rounding and SAE controls, broadcast forms, compressed displacement boundaries, gather/scatter addressing, immediate operands, scalar XMM forms, vector ZMM forms, and GPR/XMM move forms.

## APIs And Data Defined

The direct API surface is the existing two-argument `testcase` macro defined near the top of the file. In this chunk it is used as a data table:

- Argument 1 is the expected machine-code byte list, almost always beginning with EVEX prefix byte `0x62`.
- Argument 2 is the NASM source instruction expected to encode to those bytes.
- When assembled with `-DBIN`, the macro emits the literal bytes with `db`.
- When assembled with `-DSRC`, the macro emits the instruction itself.

Visible instruction coverage includes these families:

- Fused negative multiply-subtract: continuation of `vfnmsub132ps`, plus `vfnmsub132sd`, `vfnmsub132ss`, full `vfnmsub213*`, and full `vfnmsub231*` groups.
- Floating gather and exponent/mantissa operations: `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vgetexp*`, and `vgetmant*`.
- Insert, min/max, multiply, and move operations: `vinsertf32x4`, `vinsertf64x4`, `vinserti32x4`, `vinserti64x4`, `vinsertps`, `vmax*`, `vmin*`, `vmul*`, and a broad `vmov*` section.
- Packed integer arithmetic, logic, blend, compare, compress/expand, permute, gather, min/max, sign/zero-extension, multiply, OR, scatter, shuffle, and shift operations: `vpabs*`, `vpadd*`, `vpand*`, `vpblendm*`, `vpbroadcast*`, `vpcmp*` and pseudo-compare mnemonics, `vpcompressd`, `vpermd`, `vpermil*`, `vpermpd`, `vpermps`, `vpermq`, `vpexpand*`, `vpgather*`, `vpmax*`, `vpmin*`, `vpmovsx*`, `vpmovzx*`, `vpmul*`, `vpor*`, `vpscatter*`, `vpshufd`, `vpslld`, `vpsllq`, and the beginning of `vpsllvd`.

The test data also covers several operand classes:

- Register-register-register forms using high EVEX registers, commonly `zmm30,zmm29,zmm28` or scalar `xmm30,xmm29,xmm28`.
- Masking and zeroing forms such as `{k7}` and `{k7}{z}` for normal vector/scalar operations, and `{k1}` for gather/scatter memory masks.
- Embedded rounding controls `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}` and SAE-only forms `{sae}` where the instruction family allows them.
- Full-width memory operands such as `ZWORD [rcx]`, `YWORD [rcx]`, `OWORD [rcx]`, `QWORD [rcx]`, and `DWORD [rcx]`.
- Broadcast memory operands such as `QWORD [rcx]{1to8}` and `DWORD [rcx]{1to16}`.
- Complex SIB addressing through examples such as `[rax+r14*8+0x123]`, `[r14+zmm31*8+0x7b]`, `[r14+ymm31*8+0x7b]`, `[r9+zmm31*1+0x100]`, and `[rcx+zmm31*4+0x400]`.
- Compressed displacement boundary checks using pairs like `+0x1fc0` versus `+0x2000`, `-0x2000` versus `-0x2040`, `+0x3f8` versus `+0x400`, `-0x400` versus `-0x408`, `+0x1fc` versus `+0x200`, and `-0x200` versus `-0x204`.
- Immediate operands for insert, getmant, compare, permute, and shuffle forms, including examples like `0xab`, `0x7b`, and mode immediates on `vgetmant*`/`vpcmp*`.

## Control Flow

There is no branch or runtime control flow in the chunk. The effective build/test flow is macro-driven:

1. The file is assembled in 64-bit mode.
2. Each `testcase` invocation expands according to the active preprocessor symbol.
3. With `BIN`, NASM emits the byte list from the first macro argument, producing the expected binary stream.
4. With `SRC`, NASM assembles the instruction from the second macro argument, producing NASM's actual encoding.
5. The surrounding NASM test harness compares the two output streams, so any mismatch in EVEX prefix bits, opcode map, ModRM/SIB, displacement width, immediate byte, mask field, zeroing bit, broadcast bit, or rounding/SAE bit is detected as an encoding regression.

The row order is linear and grouped by mnemonic. There are no local labels or fall-through semantics; each line is an independent encoding assertion.

## State And Data Effects

The chunk has no mutable program state of its own. The apparent architectural effects of the listed instructions are not executed by the test; they are assembled as bytes. The important state is the generated binary output stream and NASM's parser/encoder state while processing EVEX operands.

State encoded by the visible test rows includes:

- EVEX prefix state: opcode-map selection, operand-size element type, vector length, EVEX.vvvv register fields, high-register extension bits, opmask fields, zeroing/merging behavior, broadcast/rounding/SAE bits, and compressed displacement scale.
- ModRM/SIB/displacement state: register-direct operands, base-only memory, complex base/index/scale forms, signed 8-bit compressed displacement encodings, and fallback 32-bit displacement encodings just outside compressed ranges.
- Immediate state: one-byte immediates for `vinsert*`, `vinsertps`, `vgetmant*`, `vpcmp*`, `vpermil*`, `vpermq`, and `vpshufd`.
- Operand-size state: XMM scalar and move forms, OWORD/YWORD/ZWORD memory widths, DWORD/QWORD scalar and broadcast widths, GPR move forms for `vmovd`/`vmovq`, and non-temporal store/load forms.

## Dependencies

- The chunk depends on the `testcase` macro and `bits 64` directive defined before the requested line range in the same file.
- It depends on NASM's AVX-512F parser and encoder recognizing Intel syntax, EVEX register names, opmask syntax, broadcast syntax, rounding/SAE modifiers, gather/scatter vector-index addressing, and explicit memory-size tokens such as `ZWORD`, `YWORD`, and `OWORD`.
- The file header states that the cases were converted from the GNU binutils GAS AVX-512F Intel-syntax test source. Correctness therefore depends on the converted byte lists remaining aligned with both NASM syntax and the upstream expected encodings.
- The surrounding test infrastructure is outside the chunk. It is responsible for assembling the file with the proper `-DBIN` and `-DSRC` modes and comparing generated binaries.
- The line range depends on earlier and later chunks for complete mnemonic groups: the requested range starts after earlier `vfnmsub132ps` register and base memory forms, and stops before the remaining `vpsllvd` displacement and broadcast rows.

## Risks And Invariants

- Byte-list fidelity is the central invariant. The first macro argument is the expected oracle, so changing a byte can mask or create an encoder regression.
- Source instruction fidelity is equally important. A typo in the second macro argument may still assemble but test a different operand form, mask behavior, displacement width, or EVEX bit.
- Many rows intentionally differ by one operand modifier or boundary displacement. Bulk edits can easily collapse coverage, especially the compressed displacement edge cases.
- Repeated gather/scatter rows appear intentional in this converted test data. Duplicate-looking lines such as repeated `[r14+zmm31*8+0x7b]` and `[r14+ymm31*8+0x7b]` cases should not be removed without checking the upstream generator and expected binary layout.
- Scalar forms commonly require `{k7}` in these rows, while vector forms often include unmasked, masked, zeroing, and SAE/rounding variants. Treating those patterns as interchangeable would lose coverage of EVEX aaa/z/RC/SAE encoding bits.
- Memory-size tokens are part of the test contract. Removing `ZWORD`, `YWORD`, `OWORD`, `QWORD`, or `DWORD` can change NASM's operand inference path.
- Pseudo-compare mnemonics such as `vpcmpeqd`, `vpcmpneqd`, `vpcmpnltuq`, and related signed/unsigned variants encode compare immediates. Their byte streams are tied to both mnemonic aliasing and immediate selection.
- The chunk is generated-style data. Manual reformatting should preserve line order because the binary stream comparison is positional.

## Unresolved Cross-Chunk References

- Lines before 3516 contain the start of the `vfnmsub132ps` group, including register, mask, zeroing, rounding, base memory, SIB memory, and initial broadcast forms. This chunk only sees its displacement-tail rows.
- Lines after 5263 contain the rest of `vpsllvd`, including the remaining displacement and broadcast variants beginning at line 5264.
- The `testcase` macro definition, file metadata, source provenance, and `bits 64` directive are outside the requested chunk but are required to interpret every row here.
- The final per-file coverage story for `avx512f.asm` requires neighboring chunks for earlier AVX-512F arithmetic/logic instructions and later shift/subtract/unpack/XOR/round/convert sections.
- The exact comparison harness and expected generated filenames are outside this chunk; they are referenced only indirectly by the file header and repository test framework.
