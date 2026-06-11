## `sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-64-intel.s`
- Purpose: exhaustive positive MC encoding test for AVX10.2 BF16 instructions in 64-bit Intel syntax. Every case pairs an assembly spelling with a `FileCheck`ed byte sequence from `llvm-mc --show-encoding`.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1`. The file validates assembler parsing plus canonical Intel-syntax pretty-printing.
- Important symbols/instruction families: scalar/vector arithmetic (`vaddbf16`, `vsubbf16`, `vmulbf16`, `vdivbf16`, `vmaxbf16`, `vminbf16`), compare/classify (`vcmpbf16`, `vcomisbf16`, `vfpclassbf16`), FMA variants (`vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`), math helpers (`vgetexpbf16`, `vgetmantbf16`, `vreducebf16`, `vrndscalebf16`, `vrcpbf16`, `vrsqrtbf16`, `vsqrtbf16`, `vscalefbf16`).
- Coverage pattern: tests XMM/YMM/ZMM widths, `{k7}` masking, `{z}` zeroing, broadcast forms like `{1to8}/{1to16}/{1to32}`, immediates (mostly `123`), RIP-relative and indexed addressing, and boundary-ish displacements such as `2032/4064/8128` and negative offsets.
- Dependencies/integration role: this is coupled to LLVM X86 TableGen/MC encoding definitions for AVX10.2 BF16 EVEX forms. It is a regression net for parser, operand typing, mask/broadcast bits, and exact opcode bytes.
- Risks/study notes: it is broad but purely positive; it does not check illegal combinations or decoder round-trips. Because the file is large and repetitive, maintenance risk is silent copy/paste drift where one width/broadcast/displacement byte is wrong but looks plausible.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-att.s`
- Purpose: 32-bit AT&T-syntax encoding checks for AVX10.2 enhanced compare instructions `vcomx*` and `vucomx*`.
- Important configuration: `llvm-mc -triple i386 --show-encoding`; unlike Intel-syntax files, operand order is source-first AT&T style and memory operands use `disp(base,index,scale)`.
- Important symbols: `vcomxsd`, `vcomxsh`, `vcomxss`, plus unordered variants `vucomxsd`, `vucomxsh`, `vucomxss`; `{sae}` forms are checked for register-register compares.
- Coverage pattern: register form plus multiple memory forms for each element size, with large positive displacement, indexed addressing, base-only, scaled-index-only, and signed boundary displacements.
- Dependencies/integration role: validates the AT&T parser, operand-size selection (`sd/sh/ss`), SAE encoding bit, and EVEX bytes for i386 mode.
- Risks/study notes: only accepted encodings are tested; there are no negative tests for unsupported masking/broadcast on these scalar compare forms. The displacement choices are useful to study how LLVM emits short vs full displacements in 32-bit EVEX encodings.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-intel.s`
- Purpose: Intel-syntax twin of the previous file for 32-bit mode, ensuring the same `vcomx*`/`vucomx*` encodings are accepted and printed canonically in Intel syntax.
- Important configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same six compare instructions, with register-register and memory-source forms; `{sae}` appears as a trailing Intel operand modifier.
- Coverage pattern: typed memory operands (`qword ptr`, `word ptr`, `dword ptr`) are explicit, so the file also checks Intel parser size resolution.
- Dependencies/integration role: complements the AT&T test by exercising the other parser frontend while sharing the same backend EVEX encoding tables.
- Risks/study notes: this file is mostly syntax-surface coverage; backend bugs would likely reproduce in both syntax variants, but parser-format regressions may only show up here.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-att.s`
- Purpose: 64-bit AT&T-syntax encoding checks for AVX10.2 `vcomx*`/`vucomx*` compare instructions.
- Important configuration: `-triple x86_64 --show-encoding`; uses high registers (`%xmm22/%xmm23`, `%r8/%r14`) and RIP-relative addressing, which specifically stress 64-bit EVEX register extension bits.
- Important symbols: same scalar compare/unordered-compare family as the 32-bit files, including `{sae}` register forms.
- Coverage pattern: high-register encodings, RIP-relative memory, scaled-index forms, and signed boundary displacements for 16/32/64-bit element sizes.
- Dependencies/integration role: checks that 64-bit operand/address encodings and EVEX.R/X/B/R' related bits are correct for these new compare forms.
- Risks/study notes: because the file uses mostly one destination/source register pair, it is good for extension-bit coverage but not for exhaustive ModRM permutations.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit AVX10.2 `vcomx*` and `vucomx*` instruction encoding tests.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: identical instruction family to the AT&T 64-bit file; typed memory operands make element-width intent explicit.
- Coverage pattern: high XMM and GPR registers, RIP-relative addressing, large positive displacements, negative scaled-index-only forms, and `{sae}` spelling in Intel syntax.
- Dependencies/integration role: validates Intel parser behavior for the same backend encoding space, especially size keywords and operand ordering.
- Risks/study notes: useful as a parser regression test, but like the AT&T version it is positive-only and does not check rejection of malformed SAE or memory combinations.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-att.s`
- Purpose: 32-bit AT&T-syntax encoding checks for narrow copy/move instructions `vmovd` and AVX10.2 `vmovw`.
- Important configuration: `-triple i386 --show-encoding`; `vmovd` still uses VEX bytes, while `vmovw` uses EVEX, so the file spans two encoding families.
- Important symbols: load and store forms of `vmovd` and `vmovw`, with explicit memory/register directionality expressed by operand order.
- Coverage pattern: large indexed addresses, base-only, scaled-index-only, and boundary displacements; `vmovw` adds byte-optimized displacements like `254` and `-256`.
- Dependencies/integration role: regression coverage for operand-direction handling and for coexistence of legacy/VEX and new EVEX move forms in the assembler.
- Risks/study notes: there is no register-to-register coverage here; focus is memory transfer encoding. The mixed VEX/EVEX presence makes this file useful when studying how AVX10.2 extends older move families rather than replacing them uniformly.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-intel.s`
- Purpose: Intel-syntax version of the 32-bit copy tests for `vmovd` and `vmovw`.
- Important configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same load/store forms, but Intel syntax makes memory width explicit via `dword ptr` and `word ptr`.
- Coverage pattern: checks both source-from-memory and destination-to-memory spellings, with identical addressing stress cases to the AT&T file.
- Dependencies/integration role: parser/front-end coverage for Intel memory-operand sizing and correct emission of VEX vs EVEX encodings.
- Risks/study notes: the file is straightforward but valuable because `vmovd` and `vmovw` differ in both encoding family and operand size; parser ambiguity bugs would likely surface here first.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-att.s`
- Purpose: 64-bit AT&T-syntax copy/move encoding checks for `vmovd` and `vmovw`.
- Important configuration: `-triple x86_64 --show-encoding`; uses high XMM/GPR registers plus RIP-relative addressing.
- Important symbols: memory load/store forms for `vmovd` and `vmovw`; `vmovd` is EVEX-encoded here because high registers require extended encoding.
- Coverage pattern: high-register memory ops, RIP-relative addressing, scaled-index-only forms, and signed displacement boundaries.
- Dependencies/integration role: ensures 64-bit address encoding and register-extension bits are correct for scalar move-style instructions, not just arithmetic/vector ops.
- Risks/study notes: this is again positive-only and mostly memory-focused. It is useful for comparing how the same mnemonic family encodes differently between 32-bit and 64-bit mode when high registers appear.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit `vmovd`/`vmovw` encoding tests.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same load/store forms, using explicit `dword ptr` and `word ptr` memory types.
- Coverage pattern: mirrors the AT&T 64-bit file with high registers, RIP-relative addresses, and displacement edge cases.
- Dependencies/integration role: validates Intel parser output against the same backend move encodings, especially for extended registers and RIP-relative memory syntax.
- Risks/study notes: low conceptual complexity, but these files often catch syntax-specific regressions after backend instruction-table changes.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-att.s`
- Purpose: large 32-bit AT&T-syntax regression suite for AVX10.2 FP8/BF8/HF8/PH conversion instructions and their encoding variants.
- Important configuration: `-triple i386 --show-encoding`; the file stresses EVEX features heavily: masks, zeroing, broadcast, SAE-style rounding controls (`{rn-sae}`, `{rz-sae}`), and multiple vector widths.
- Important symbols/instruction families: `vcvt2ps2phx`, `vcvtbiasph2bf8`, `vcvtbiasph2bf8s`, `vcvtbiasph2hf8`, `vcvtbiasph2hf8s`, `vcvthf82ph`, `vcvt2ph2bf8`, `vcvt2ph2bf8s`, `vcvt2ph2hf8`, `vcvt2ph2hf8s`, `vcvtph2bf8`, `vcvtph2bf8s`, `vcvtph2hf8`, `vcvtph2hf8s`, plus width-specific aliases like `...x`, `...y`.
- Coverage pattern: register/register forms across XMM/YMM/ZMM, masked and zero-masked forms, rounding-control forms where legal, memory-source forms with broadcast counts (`{1to4}` through `{1to32}`), and displacement thresholds matched to vector width.
- Dependencies/integration role: this is a key MC-layer conformance test for newly added AVX10.2 conversion mnemonics, operand typing rules, and EVEX control-bit layout. It exercises both mnemonic aliases and operand-width-sensitive opcode reuse.
- Risks/study notes: extremely repetitive and therefore prone to maintenance drift, but that repetition is intentional because many bugs in this space are one-bit width/mask/broadcast mistakes. The suite is positive-only and does not verify semantic aliasing or invalid-form rejection; it mainly protects exact parser-to-encoding behavior.
