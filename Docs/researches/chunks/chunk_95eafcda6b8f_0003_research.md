# Chunk Research: chunk_95eafcda6b8f_0003

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 3516-5263

## Scope

This chunk is a middle slice of NASM's AVX-512F assembler test input. It contains 1,748 `testcase` macro invocations and no macro definitions, labels, directives, procedures, or standalone executable control structure. Each row pairs an expected byte sequence with the AVX-512 Intel-syntax instruction that should assemble to those bytes.

The range begins in the middle of the `vfnmsub132ps` cases, after the register and earlier memory forms that are visible in the previous chunk. It ends in the middle of the `vpsllvd` cases, before the remaining displacement and broadcast forms and before later shift families.

## APIs And Data Defined

- The only visible API use is the two-argument `testcase` macro defined earlier in the file. In `BIN` mode its first argument emits raw expected bytes with `db`; in `SRC` mode its second argument emits the assembly instruction.
- The chunk defines test data, not reusable symbols. It contributes expected encodings for EVEX AVX-512F instruction forms.
- Floating-point arithmetic and scalar/vector forms covered here include `vfnmsub132*`, `vfnmsub213*`, `vfnmsub231*`, `vgetexp*`, `vgetmant*`, `vmax*`, `vmin*`, `vmul*`, and move instructions such as `vmovapd`, `vmovaps`, `vmovd`, `vmovq`, `vmovsd`, and `vmovss`.
- Integer/vector families covered here include `vpabs*`, `vpadd*`, `vpand*`, `vpblendm*`, `vpbroadcast*`, `vpcmp*`, `vpcmpeq*`, `vpcmpgt*`, `vpcompressd`, `vpermd`, `vpermil*`, `vpermpd`, `vpermps`, `vpermq`, `vpexpand*`, `vpmax*`, `vpmin*`, `vpmovsx*`, `vpmovzx*`, `vpmuldq`, `vpmulld`, `vpmuludq`, `vpord`, `vporq`, `vpshufd`, `vpslld`, `vpsllq`, and the start of `vpsllvd`.
- Gather/scatter coverage appears for `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vpgatherdd`, `vpgatherdq`, `vpgatherqq`, `vpscatterdd`, `vpscatterdq`, and `vpscatterqq`.
- Operand patterns intentionally stress high registers and EVEX features: `zmm30`, `zmm29`, `zmm28`, `ymm31`, `zmm31`, mask registers `{k7}` and `{k1}`, zeroing `{z}`, SAE/rounding suffixes, immediate bytes such as `0xab` and `0x7b`, scalar memory, broadcast memory, gather/scatter index addressing, and compressed displacement boundaries.

## Control Flow

There is no local branch or call control flow. Test execution is controlled by the macro and by NASM command-line defines:

1. The file is assembled as 64-bit code.
2. For each line, `testcase` either emits the expected byte list or emits the instruction under test.
3. The test harness compares the assembled instruction stream against the expected byte stream for the same rows.

The chunk's ordering is data-order control for the test stream. If a row is inserted, removed, or reordered only on one side of the expected/source generation mode, later byte comparisons can become misleading even if individual instructions are valid.

## State And Data Effects

- The chunk has no runtime mutable state. Register names and memory operands are assembly operands used to test encoders, not executed by this file as a program.
- In `BIN` mode, each row appends literal bytes to the output binary. The byte arrays are the expected EVEX prefix, opcode, ModRM/SIB, displacement, and immediate encodings.
- In `SRC` mode, each row appends the machine code produced by NASM for the listed instruction.
- Address operands are synthetic and chosen to exercise encoding state: base-only `[rcx]`, SIB forms such as `[rax+r14*8+0x123]`, compressed disp8 boundary forms around positive and negative limits, broadcast qualifiers such as `{1to8}` and `{1to16}`, and gather/scatter forms using vector index registers.
- Masking state is encoded in EVEX `aaa` bits, zeroing in EVEX `z`, vector length in EVEX `L'L`, broadcast/rounding/SAE in EVEX `b` and related fields, and high-register selection through EVEX inverted register fields.

## Dependencies

- The `testcase` macro and `bits 64` directive are defined before this chunk in `sources/nasm/travis/test/avx512f.asm`.
- The file header states that these AVX-512F cases were converted from GNU binutils gas tests using `sources/nasm/test/gas2nasm.py`.
- The test is consumed by NASM's test harness under `sources/nasm/travis`, including scripts such as `travis/nasm-t.py` and build metadata that assemble the file with `-fbin`, `-O0`, and either source or expected-byte mode.
- Correct behavior depends on NASM's parser accepting Intel AVX-512 syntax, decorators, memory-size keywords (`ZWORD`, `YWORD`, `OWORD`, `QWORD`, `DWORD`), and gather/scatter addressing syntax.
- Correct comparison depends on NASM's EVEX encoder, ModRM/SIB displacement selection, compressed displacement scaling, immediate encoding, and high-register encoding rules.

## Risks And Invariants

- The byte list must exactly match the instruction operand form on the same row. A single prefix byte change can alter mask, zeroing, broadcast, SAE, vector length, opcode map, or register-extension semantics.
- Many rows intentionally sit on compressed-displacement boundaries: for full 512-bit memory forms, examples include `+0x1fc0`, `+0x2000`, `-0x2000`, and `-0x2040`; for broadcast/scalar forms, examples include `+0x3f8/+0x400`, `+0x1fc/+0x200`, and the matching negative limits. These are high-risk because the assembler must switch between disp8*N and full disp32 at the right point.
- Duplicate-looking gather/scatter rows are visible, for example repeated `[r14+...+0x7b]` cases. They may be intentional carryovers from the upstream gas test and should not be removed as accidental duplicates without checking the original generator and expected test semantics.
- Scalar instructions with `{sae}` or explicit rounding are sensitive to legal decorator combinations. Applying vector-style decorators to scalar-only forms, or vice versa, would change parser coverage and may hide regressions.
- The file uses high numbered registers (`zmm30`, `zmm31`, `r14`, `r9`) to force EVEX and REX/X/B extension coverage. Simplifying operands to low registers would weaken the test.
- The chunk starts and ends mid-family, so local instruction-family counts are not complete coverage counts for `vfnmsub132ps` or `vpsllvd`.

## Unresolved Cross-Chunk References

- Lines before 3516 contain the file header, macro definition, `bits 64`, and earlier AVX-512F test families. The beginning of the `vfnmsub132pd` and `vfnmsub132ps` family is outside this chunk.
- Lines after 5263 complete the `vpsllvd` memory/broadcast forms and continue into later shift and AVX-512F instruction families.
- The exact harness comparison behavior is outside this chunk; this range only shows the testcase rows consumed by that harness.
- The upstream binutils source test and the conversion script determine why some rows are duplicated or ordered as shown. That provenance is referenced in the file header but not visible inside this chunk.
