## `sources/llvm-project/llvm/test/MC/X86/avx512vl_gfni-att.s`
- Purpose: `llvm-mc`/`FileCheck` coverage for AVX-512VL GFNI encodings in AT&T syntax, specifically `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb`.
- Important configuration: `-triple x86_64-unknown-unknown --show-encoding`; exercises XMM and YMM forms, immediate operands (`$7`), mask forms (`{%k2}`), and memory broadcast forms like `{1to2}`/`{1to4}`.
- Dependencies/integration: depends on X86 MC parser, EVEX encoder, register/mask parsing, displacement compression rules, and FileCheck string matching.
- Integration role: regression net for AVX-512VL GFNI operand ordering and EVEX bits across register, memory, masked, and broadcasted forms.
- Risks/study notes: broad displacement coverage suggests sensitivity to compressed-disp scaling by vector width; the file is encoding-centric only, so semantic execution behavior is intentionally untested.

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_vaes-att.s`
- Purpose: verifies EVEX encodings for AVX-512VL VAES ops in AT&T syntax: `vaesenc`, `vaesenclast`, `vaesdec`, `vaesdeclast`.
- Important configuration: `-triple x86_64-unknown-unknown`; covers XMM/YMM register and memory forms, including extreme positive/negative displacements and high-numbered vector registers like `%xmm21`.
- Dependencies/integration: exercises X86 MC instruction matching and EVEX encoding for VAES VL forms.
- Integration role: ensures the AVX-512VL AES forms do not regress from older VEX VAES encodings and that register-extension bits are emitted correctly.
- Risks/study notes: there are no mask/broadcast/zeroing cases here, so the test scope is narrower than the GFNI/VNNI files; it is mainly about opcode map and addressing.

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_vnni-att.s`
- Purpose: encoding test for AVX-512VL VNNI dot-product instructions in AT&T syntax: `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.
- Important configuration: uses `--show-encoding` on `x86_64`; covers XMM/YMM widths, low and high registers, masked forms with `k2`, and many memory-addressing variants.
- Dependencies/integration: depends on EVEX VNNI instruction definitions, mask operand parsing, and compressed-displacement handling.
- Integration role: validates VL VNNI encoding matrix across width, mask, and register-extension combinations.
- Risks/study notes: this is a large combinatorial regression file; duplicated patterns are deliberate because VNNI bugs often appear only in specific register-bank or width combinations.

## `sources/llvm-project/llvm/test/MC/X86/avx512vlvpclmul.s`
- Purpose: tests AVX-512VL `vpclmulqdq` encodings with immediate operand in XMM and YMM forms.
- Important configuration: `-triple x86_64-unknown-unknown`; covers `$1`, register forms, and memory forms with varied displacements.
- Dependencies/integration: touches EVEX encoding for carry-less multiply and immediate-byte placement.
- Integration role: catches regressions where VL `vpclmulqdq` might be encoded as legacy/VEX CLMUL or with wrong EVEX width bits.
- Risks/study notes: narrower than most neighboring files: no masks, broadcasts, or alternate immediates, so failures here likely point to opcode/immediate/addressing issues.

## `sources/llvm-project/llvm/test/MC/X86/avx512vnni-att.s`
- Purpose: ZMM-width companion to the VL VNNI tests, validating full AVX-512 VNNI encodings in AT&T syntax.
- Important configuration: `-triple x86_64-unknown-unknown`; covers ZMM register/memory forms, high registers, `k2` masking, and large displacement values.
- Dependencies/integration: uses EVEX ZMM encoding paths, mask register encoding, and zmm-sized compressed displacement rules.
- Integration role: ensures full-width VNNI support is stable independently of the VL subset.
- Risks/study notes: compare this with the VL file to study how EVEX P2 bits change between YMM/XMM and ZMM encodings; semantics are not checked, only emitted bytes.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-att.s`
- Purpose: validates 32-bit-target AT&T syntax encodings for `vp2intersectd`/`vp2intersectq` across XMM/YMM/ZMM.
- Important configuration: `-triple i386 -show-encoding`; includes broadcast memory forms like `{1to8}`, `{1to4}`, `{1to2}` and varying destination mask registers such as `%k0` and `%k6`.
- Dependencies/integration: exercises 32-bit addressing, EVEX mask-destination syntax, element-size-dependent broadcast factors, and MC parsing for VP2INTERSECT.
- Integration role: regression coverage for the unusual VP2INTERSECT operand model where the destination is a mask register rather than a vector register.
- Risks/study notes: repeated cases with different registers are important because VP2INTERSECT stresses EVEX register-extension fields plus broadcast interpretation.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-intel.s`
- Purpose: Intel-syntax twin of the 32-bit VP2INTERSECT AT&T test.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1`; checks Intel operand order like `k0, zmm1, zmm2` and typed memory operands (`zmmword ptr`, `qword ptr`).
- Dependencies/integration: relies on Intel-syntax parser, operand pretty-printing, and the same EVEX encoding backend as the AT&T file.
- Integration role: proves both syntax frontends map to identical encodings for the same instruction family.
- Risks/study notes: useful for studying syntax-only differences; encoded bytes are intentionally identical to the AT&T version, so mismatches isolate parser/printing bugs.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for `vp2intersectd`/`vp2intersectq`.
- Important configuration: `-triple x86_64`; uses `%rdi/%rsi`, high vector registers like `%zmm9`, and broadcast forms from memory.
- Dependencies/integration: tests 64-bit addressing and EVEX register extension in the VP2INTERSECT encoder.
- Integration role: complements the 32-bit file by checking the same instruction family under 64-bit addressing and register naming.
- Risks/study notes: the move from `%zmm4` to `%zmm9`/`%ymm9`/`%xmm9` is useful for verifying high-register encoding paths, not just syntax translation.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit VP2INTERSECT tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1`; checks typed memory operands and Intel ordering with mask destination first.
- Dependencies/integration: Intel parser plus EVEX encoding backend for 64-bit target mode.
- Integration role: protects the Intel frontend for a relatively uncommon AVX-512 instruction family with broadcasted scalar memory operands.
- Risks/study notes: because the underlying encodings mirror the AT&T file, this is primarily a parser/pretty-printer regression suite.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-att.s`
- Purpose: tests AVX-512VL VP2INTERSECT encodings in 32-bit AT&T syntax for XMM/YMM `d` and `q` element variants.
- Important configuration: `-triple i386-unknown-unknown`; includes scaled-index addressing, boundary displacements, and broadcast forms with width-specific factors.
- Dependencies/integration: exercises VL-only EVEX forms, 32-bit addressing, and mask destinations.
- Integration role: narrows VP2INTERSECT coverage to the VL subset, which has different width bits and compressed-disp behavior from ZMM forms.
- Risks/study notes: note how displacement limits differ between XMM and YMM cases, indicating width-scaled addressing expectations.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-intel.s`
- Purpose: Intel-syntax counterpart for 32-bit AVX-512VL VP2INTERSECT.
- Important configuration: uses Intel typed operands like `ymmword ptr`/`dword ptr`/`qword ptr`, keeping broadcast factors explicit.
- Dependencies/integration: Intel parser plus VL EVEX encoder.
- Integration role: confirms operand-order and memory-type parsing for VL VP2INTERSECT in 32-bit mode.
- Risks/study notes: this file is especially useful for understanding how LLVM distinguishes full-vector memory operands from scalar-broadcast memory operands in Intel syntax.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for AVX-512VL VP2INTERSECT `d`/`q` forms.
- Important configuration: `-triple x86_64-unknown-unknown`; covers `%xmm23/%ymm23` with `%xmm24/%ymm24`, RIP-relative broadcast memory, and high GPR/index register combinations.
- Dependencies/integration: depends on 64-bit address encoding, RIP-relative memory parsing, EVEX VL width handling, and mask-register destination encoding.
- Integration role: stresses the encoder with high-numbered registers and 64-bit-only addressing modes absent from the 32-bit variant.
- Risks/study notes: RIP-relative broadcast cases are a likely regression point because they combine EVEX broadcast with special addressing encoding.

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit AVX-512VL VP2INTERSECT tests.
- Important configuration: typed Intel memory operands with RIP-relative broadcast scalars, plus high vector registers and high index/base registers.
- Dependencies/integration: Intel parser, memory operand classification, EVEX VL encoding.
- Integration role: keeps Intel syntax aligned with AT&T coverage for tricky VL+broadcast+RIP-relative combinations.
- Risks/study notes: this is a good parser study file because it shows the exact Intel spellings LLVM expects for scalar broadcasts in VL forms.

## `sources/llvm-project/llvm/test/MC/X86/avx512vpclmul.s`
- Purpose: full-width AVX-512 `vpclmulqdq` encoding checks for ZMM in AT&T syntax.
- Important configuration: `-triple x86_64-unknown-unknown`; tests `$1` immediate, register form, and representative memory forms with wide displacements.
- Dependencies/integration: EVEX carry-less multiply encoding, immediate-byte placement, and ZMM-width address scaling.
- Integration role: complements the VL file so both AVX-512 width families are covered.
- Risks/study notes: coverage is intentionally minimal but sufficient to catch opcode-map or width-bit regressions.

## `sources/llvm-project/llvm/test/MC/X86/avx512vpopcntdq-64-att.s`
- Purpose: encoding test for 64-bit-target AVX-512 `vpopcntd`/`vpopcntq` in AT&T syntax.
- Important configuration: covers ZMM forms, mask merge and zeroing (`{%k6}`, `{z}`), broadcast scalar memory (`{1to8}`, `{1to16}`), and displacement boundaries.
- Dependencies/integration: relies on EVEX mask/zeroing bits, scalar-broadcast encoding, high-register support, and compressed displacement rules.
- Integration role: strong regression coverage for a unary instruction family that still uses a large EVEX feature surface.
- Risks/study notes: the boundary cases around `4064/4096` and `508/512` show where compressed displacement stops fitting and full displacements begin.

## `sources/llvm-project/llvm/test/MC/X86/avx_clmul-att.s`
- Purpose: VEX-era CLMUL syntax coverage, including mnemonic aliases `vpclmulhqhqdq`, `vpclmulhqlqdq`, `vpclmullqhqdq`, `vpclmullqlqdq`, plus raw `vpclmulqdq`.
- Important configuration: `-triple x86_64-unknown-unknown`; verifies that aliases lower to `vpclmulqdq` with the correct immediate (`0x11`, `0x01`, `0x10`, `0x00`).
- Dependencies/integration: depends on mnemonic alias mapping in the assembler frontend and correct VEX encoding.
- Integration role: protects legacy AVX CLMUL user-facing spellings that are semantically just immediate presets.
- Risks/study notes: this file is more about parser alias handling than raw opcode generation.

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-att.s`
- Purpose: 32-bit AT&T syntax tests for AVX NE-convert/broadcast instructions, including BF16 and FP16-related families.
- Important configuration: `-triple i686-unknown-unknown`; covers `vbcstnebf162ps`, `vbcstnesh2ps`, `vcvtnee*`, `vcvtneo*`, and `{vex} vcvtneps2bf16`, across XMM/YMM widths and many displacement ranges.
- Dependencies/integration: VEX parser/encoder, width-specific memory-size checking, legacy `{vex}` prefix selection, and conversion instruction definitions.
- Integration role: regression coverage for a specialized conversion subset where instruction naming and operand sizes are easy to mis-wire.
- Risks/study notes: the file mixes scalar-broadcast-like loads and packed conversion loads; study memory operand sizes carefully because the same mnemonic family changes required load width.

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-intel.s`
- Purpose: Intel-syntax twin of the 32-bit NE-convert test.
- Important configuration: typed memory operands (`word ptr`, `xmmword ptr`, `ymmword ptr`) make the required source width explicit; also checks `{vex} vcvtneps2bf16`.
- Dependencies/integration: Intel parser and memory-type validation layered over the same VEX encoder.
- Integration role: ensures the frontend correctly interprets the family’s varied source widths in Intel syntax.
- Risks/study notes: this file is especially useful for understanding operand typing, since Intel syntax exposes distinctions that are implicit in AT&T spellings.

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for the same NE-convert/broadcast family as the 32-bit file.
- Important configuration: uses `%rip` memory, high base/index registers like `%r8`/`%r14`, and the same XMM/YMM split across `vbcstne*`, `vcvtnee*`, `vcvtneo*`, and `{vex} vcvtneps2bf16*`.
- Dependencies/integration: 64-bit address encoding, RIP-relative handling, and VEX conversion encoders.
- Integration role: complements the 32-bit file with 64-bit-only addressing paths and register-extension cases.
- Risks/study notes: `%rip` forms make this a good reference for how these instructions behave with position-independent addressing.

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit NE-convert test suite.
- Important configuration: explicit memory types plus RIP-relative Intel spellings; includes the `{vex}`-forced `vcvtneps2bf16`.
- Dependencies/integration: Intel parser, typed memory operand checking, VEX encoder, RIP-relative parsing.
- Integration role: keeps Intel syntax and AT&T syntax in sync for a large, detail-heavy instruction family.
- Risks/study notes: because the source widths vary between `word`, `xmmword`, and `ymmword`, parser bugs would likely appear here before anywhere else.

## `sources/llvm-project/llvm/test/MC/X86/avx_vaes-att.s`
- Purpose: VEX-era AVX VAES encoding checks in AT&T syntax for YMM forms.
- Important configuration: `-triple x86_64-unknown-unknown`; tests `vaesenc`, `vaesenclast`, `vaesdec`, `vaesdeclast` with register and memory operands.
- Dependencies/integration: VEX encoding for VAES, address parsing, and instruction selection separate from the EVEX AVX-512VL VAES paths.
- Integration role: baseline regression coverage for non-EVEX AVX VAES support.
- Risks/study notes: unlike the AVX-512VL VAES file, this one has no masks or high-reg extension cases; it mainly guards the legacy encoding path.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-32-intel.s`
- Purpose: 32-bit Intel-syntax tests for VEX AVXVNNI instructions enabled by `-mattr=+avxvnni`.
- Important configuration: uses `{vex}` forms of `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`; covers XMM/YMM widths and typed memory operands.
- Dependencies/integration: feature gating via `+avxvnni`, Intel parser, VEX encoder, and width-specific displacement scaling.
- Integration role: protects the newer AVXVNNI VEX path, distinct from EVEX AVX-512 VNNI.
- Risks/study notes: this file is valuable for comparing how identical mnemonics map to VEX instead of EVEX when the feature set and spelling demand it.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for VEX AVXVNNI instructions with `-mattr=+avxvnni`.
- Important configuration: includes `%rip` addressing, high GPR/index registers, XMM/YMM widths, and all four VNNI dot-product mnemonics.
- Dependencies/integration: AVXVNNI feature gating, VEX encoder, 64-bit address handling.
- Integration role: ensures the VEX AVXVNNI implementation works in 64-bit mode and does not require EVEX.
- Risks/study notes: the explicit `{vex}` marker documents intent and helps catch accidental re-routing to EVEX encodings.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-intel.s`
- Purpose: Intel-syntax companion to the 64-bit AVXVNNI AT&T file.
- Important configuration: uses typed Intel memory operands, RIP-relative loads, and `{vex}` spellings for the four dot-product instructions.
- Dependencies/integration: Intel parser, AVXVNNI feature gate, VEX encoder.
- Integration role: keeps the Intel frontend aligned with the 64-bit AT&T AVXVNNI coverage.
- Risks/study notes: compare directly with the AT&T version to separate operand-order issues from encoding issues.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-att-32.s`
- Purpose: 32-bit AT&T syntax version of the AVXVNNI VEX tests.
- Important configuration: `-mattr=+avxvnni`; covers XMM/YMM, register and memory forms, and all four dot-product mnemonics, with explicit `{vex}` where needed.
- Dependencies/integration: AVXVNNI instruction definitions, VEX encoding, and 32-bit address parsing.
- Integration role: completes the AVXVNNI syntax/target matrix by pairing with the Intel 32-bit and 64-bit tests.
- Risks/study notes: the file mirrors the Intel 32-bit coverage closely, so divergence between the two would strongly indicate a parser-side regression rather than backend encoding drift.
