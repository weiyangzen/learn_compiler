## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-lig.s`
Purpose: assembler-input stress test for EVEX-encoded scalar x86-64 instructions whose `L` field is ignored. It exercises a very broad matrix of accepted spellings and operand forms rather than implementing runtime logic.

Important symbols/configuration: `.text`, `_start`, then a long AT&T block followed by `.intel_syntax noprefix`. Coverage includes scalar FP arithmetic, compares, conversions, FMA/FMSUB variants, reciprocal/sqrt helpers, moves, fixup/round/mantissa/exponent ops, and unsigned-conversion forms. EVEX features under test are mask registers (`{%k7}` / `k5{k7}`), zeroing `{z}`, SAE and rounding controls (`{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), immediate predicates, and memory displacements chosen around compressed-disp8 boundaries like `1016/1024/-1024/-1032` and `508/512/-512/-516`.

Dependencies: relies on GAS x86 parser/encoder support for EVEX, both AT&T and Intel syntaxes, scalar AVX-512/AVX512ER-style mnemonics, high XMM/K registers, and relocation-free effective addresses.

Integration role: this is a positive-acceptance corpus for the `gas/i386` testsuite. The file’s value is in breadth: it checks that the assembler accepts the full Cartesian product of syntax variants that should map to EVEX LIG encodings.

Risks: the file is source-only and does not show expected bytes here, so actual encoding validation depends on companion tests not included in the prompt. Its size makes omissions or duplicated coverage hard to spot manually. It is also almost entirely positive coverage; rejection behavior for illegal combinations is not visible.

Study notes: use this as a reference for EVEX scalar syntax shape. The disp8 boundary choices are especially useful for understanding compressed displacement scaling, and the dual-syntax halves show the operand-order differences very clearly.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-only.s`
Purpose: regression test for instructions that should assemble without an explicit `{evex}` prefix when a memory operand already forces EVEX encoding.

Important symbols/configuration: `.text`, `_start`; small AT&T-only corpus covering `vpsrlw`, `vpsraw`, `vpsllw`, `vpsrad`, `vpsraq`, `vpsrldq`, `vpslldq`, `vpsrld`, `vpslld`, `vpsrlq`, `vpsllq`. `vpsraq` appears in register-register, memory-register, and register-source forms.

Dependencies: depends on GAS choosing EVEX automatically from operand form, especially for memory-source variants.

Integration role: narrow parser/encoding regression fixture for EVEX auto-selection logic.

Risks: no Intel-syntax mirror here, and only positive cases are shown. The comment indicates the intent is specific to prefix elision, so failures elsewhere could be hard to distinguish without companion expected-output files.

Study notes: this is a good minimal example of “operand shape implies EVEX.” Compare it mentally with files that force `{evex}` explicitly.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig.s`
Purpose: assembler test for EVEX instructions with `WIG` semantics, plus a few explicitly EVEX-forced legacy-ish extract/insert forms.

Important symbols/configuration: `.text`, `_start`, then AT&T and Intel syntax halves. It covers `vextractps`, explicit `{evex}` uses on `vpextrb/vpextrw/vpinsrb/vpinsrw`, and many sign/zero-extension moves to `zmm` destinations such as `vpmovsxbd`, `vpmovsxbq`, `vpmovsxwd`, `vpmovsxwq`, `vpmovzxbd`, `vpmovzxbq`, `vpmovzxwd`, `vpmovzxwq`. Masking and `{z}` are tested, with displacement boundary values scaled to operand width (`1016/1024`, `2032/2048`, `4064/4096` and negatives).

Dependencies: depends on EVEX masked-destination syntax, zmm register support, Intel/AT&T syntax parity, and `{evex}` / `{store}` prefix handling.

Integration role: focused EVEX WIG acceptance suite, especially for move/extend encodings and cases where EVEX must be selected explicitly.

Risks: explicit `{evex}` cases suggest ambiguity with non-EVEX encodings, so parser precedence is sensitive. As with other tests here, byte-exact expectations are not visible in this prompt.

Study notes: the scaling of disp8 limits across byte/word/dword expansion ops is the most informative part. It shows how test authors encode compressed-disp knowledge directly into source operands.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig2.s`
Purpose: targeted regression for non-WIG EVEX instructions when assembler option `-mevexwig=1` is enabled.

Important symbols/configuration: tiny `.text`/`_start` fixture with `vcvtsi2ss`, `vcvtsi2sd`, `vcvtusi2ss`, `vcvtusi2sd`; includes one `{rd-sae}` form and plain forms.

Dependencies: depends on an external assembler option not encoded in the file itself. The file only makes sense in a harness that passes `-mevexwig=1`.

Integration role: option-sensitive parser/encoding regression test, likely guarding behavior changes introduced by the `-mevexwig` mode.

Risks: because the controlling flag is outside the source, this file alone is ambiguous. Coverage is intentionally narrow and may only catch a specific historical bug.

Study notes: the contrast between SAE and non-SAE forms suggests the option affects EVEX eligibility/selection for conversion instructions rather than just mnemonic acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-f16c.s`
Purpose: positive assembly test for 64-bit F16C conversion instructions.

Important symbols/configuration: `.text`, label `foo`, AT&T and Intel syntax halves. Covered instructions are `vcvtph2ps` and `vcvtps2ph`, using both XMM and YMM destinations/sources, memory operands, and immediate rounding control `$0x2` / `0x2`.

Dependencies: depends on GAS support for F16C mnemonics, operand-width decoding, immediate parsing, and both explicit and size-inferred Intel memory operands (`[rcx]`, `QWORD PTR`, `XMMWORD PTR`).

Integration role: compact syntax/operand coverage for F16C encoding in 64-bit mode.

Risks: only a single immediate value is exercised. Intel-syntax memory operands mix explicit and implicit sizes, so failures could expose parser ambiguity.

Study notes: this is a concise reference for how half-precision conversions flip source/destination widths. The Intel half shows where GAS can infer memory size versus where size keywords are supplied.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fma-scalar.s`
Purpose: scalar AVX FMA acceptance test in 64-bit mode.

Important symbols/configuration: `.text`, `_start`, AT&T then Intel syntax. It enumerates all 132/213/231 orderings for `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*` on both `sd` and `ss` forms, each with register and memory-source variants.

Dependencies: depends on GAS handling three-operand AVX FMA syntax and operand order differences between AT&T and Intel forms. Memory coverage is deliberately simple: mostly `(%rcx)` / `[rcx]`.

Integration role: baseline scalar FMA parser/encoder fixture, smaller and more focused than the mixed-width `x86-64-fma.s`.

Risks: no displacement or alternate base/index coverage beyond a single memory form. No negative tests for invalid operand orderings appear here.

Study notes: useful for learning the semantic meaning of 132/213/231 operand permutations, since the two syntax modes expose the same encodings with reversed textual ordering.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fma.s`
Purpose: broad 64-bit FMA instruction suite spanning packed and scalar widths.

Important symbols/configuration: `.text`, `_start`, then large AT&T and Intel syntax mirrors. It covers packed `pd/ps` on YMM and XMM, add-sub/sub-add families, negative fused variants, and scalar `sd/ss`. Some XMM memory cases intentionally use `%xmm7` as destination for memory forms, showing destination register need not match the all-register examples.

Dependencies: depends on AVX FMA mnemonics, operand-width resolution across 256/128/64/32-bit memory forms, and consistent syntax translation between AT&T and Intel.

Integration role: comprehensive FMA syntax/operand coverage test for GAS i386/x86-64. It likely acts as the main positive corpus for standard FMA3 encodings.

Risks: source volume is high, but address diversity is low, so it stresses mnemonic/operand combinations more than addressing. The file does not show expected opcodes, so encoding distinctions between nearby mnemonics are validated elsewhere.

Study notes: read this alongside `x86-64-fma-scalar.s`; this file generalizes the same 132/213/231 structure to packed and mixed-sign families.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fma4.s`
Purpose: test AMD FMA4 four-operand instruction syntax in 64-bit mode.

Important symbols/configuration: `.text`, `_start`; AT&T syntax only in the visible prompt. It covers `vfmadd*`, `vfmaddsub*`, `vfnmadd*`, `vfnmsub*`, scalar and packed forms, true four-register forms, memory in different operand positions, and a few more complex addressing expressions like `0x01(%rdx,%rbx,8)` and `0x80(%rcx,%rax,4)`.

Dependencies: depends on GAS support for legacy FMA4 mnemonics and four-operand parsing, which differs materially from the FMA3 files.

Integration role: specialized regression/acceptance suite for an older instruction family that can be confused conceptually with FMA3 but has a different operand model.

Risks: no Intel-syntax mirror is shown, so syntax parity is not exercised here. Because memory appears in multiple operand positions, parser bugs could be subtle if only some forms encode correctly.

Study notes: this file is the clearest prompt-visible contrast between FMA3 and FMA4: four explicit inputs/outputs instead of the 132/213/231 permutation scheme.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fred.s`
Purpose: minimal acceptance test for FRED instructions in 64-bit mode.

Important symbols/configuration: `.text`, `_start`, two instructions in AT&T-ish mode and repeated after `.intel_syntax noprefix`: `erets` and `eretu`.

Dependencies: depends on GAS recognizing the new FRED mnemonics independent of syntax mode.

Integration role: smoke test for parser support of newly added architectural instructions.

Risks: extremely narrow. It checks mnemonic acceptance only; no operand, prefix, or mode-error coverage is present.

Study notes: because these are operandless instructions, this file mostly guards keyword-table and opcode mapping correctness.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fsgs.s`
Purpose: test FSGSBASE instruction support for 32-bit and 64-bit general registers in 64-bit mode.

Important symbols/configuration: `.text`, label `foo`, AT&T then Intel syntax. It covers `rdfsbase`, `rdgsbase`, `wrfsbase`, `wrgsbase` with low and extended registers (`ebx/rbx/r8d/r8`). It also includes `data16 rdfsbase %ecx`, a standalone `repe`, and raw `.insn 0x0fae/3, %cx`.

Dependencies: depends on FSGSBASE mnemonic support, operand-size prefix handling, extended-register encoding, and low-level `.insn` parsing.

Integration role: both a high-level mnemonic test and a low-level escape hatch test around the same opcode space.

Risks: the `repe` line and raw `.insn` are easy to misread; they likely target prefix/opcode corner cases, but the intended expected behavior is not visible here. No negative checks for illegal operand sizes are shown.

Study notes: the mixed use of named mnemonics and `.insn` suggests historical parser ambiguity or a need to verify exact prefix treatment.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fxsave.s`
Purpose: acceptance test for `fxsave`/`fxrstor` and their `64` suffixed forms with 64-bit addressing.

Important symbols/configuration: `.text`, label `foo`, AT&T and Intel syntax halves. It exercises plain base, base+index, and extended-register addressing with `rax`, `r8`, `r15`.

Dependencies: depends on GAS support for the legacy x87/SSE state-save mnemonics in 64-bit mode and correct encoding of the `64` suffixed variants.

Integration role: focused address-form regression for FXSAVE/FXRSTOR family parsing.

Risks: only memory forms are tested, which is appropriate for the instructions but offers little variation beyond address encoding. Intel syntax omits some `r8+r15` cases for `fxsave64`, so symmetry is not perfect.

Study notes: this is mostly about address encoding, not semantics. It is a good reminder that the `64` suffix is explicit source syntax in GAS.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gfni.s`
Purpose: 64-bit test for GFNI instructions on XMM operands and memory sources.

Important symbols/configuration: `.text`, `_start`, AT&T and Intel syntax. Covered instructions are `gf2p8mulb`, `gf2p8affineqb`, and `gf2p8affineinvqb`, with immediate values `0xab` and `123`, plus memory operands using a large indexed displacement and a disp8-friendly `2032(%rdx)`.

Dependencies: depends on GFNI mnemonic support, immediate parsing, XMM/memory operand typing, and Intel-size keywords.

Integration role: compact positive corpus for GFNI encoding acceptance.

Risks: only XMM-width forms are visible; wider vector variants are not exercised here. Large negative displacement and disp8 cases are sampled but not exhaustively.

Study notes: the two affine instructions differ only by inversion behavior in the mnemonic, making this file useful for spotting parser mix-ups between closely related opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gidt.s`
Purpose: verify descriptor-table load/store mnemonics in 64-bit mode.

Important symbols/configuration: `.text`, label `foo`; tests `sidt`, `lidt`, `sgdt`, `lgdt` and their `q` suffixed aliases, all on `(%rax)`, followed by `.p2align 4,0`.

Dependencies: depends on GAS recognizing both unsuffixed and explicit `q` forms for the same address size.

Integration role: small regression fixture for privileged descriptor-table instruction spellings.

Risks: only one addressing mode is exercised, and no Intel-syntax mirror is present. The actual distinction between suffixed and unsuffixed spellings is not documented in-file.

Study notes: the value here is mnemonic normalization, not operand complexity.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel-2.s`
Purpose: test `@GOTPCREL` relocations used in data-movement and `push` expressions with additive offsets.

Important symbols/configuration: `.text`, label `foo`; `movq foo@GOTPCREL(%rip), %rax`, then `push foo@GOTPCREL + eight(%rip)` and `push foo@GOTPCREL - eight(%rip)`, with `.equ eight, 8`.

Dependencies: depends on ELF x86-64 relocation expression parsing, symbol arithmetic around `@GOTPCREL`, and RIP-relative addressing.

Integration role: narrow relocation-expression regression test, especially for arithmetic around a relocation modifier.

Risks: small and expression-specific. The actual relocation type/emission is not visible without assembler output.

Study notes: this file is mainly about parser acceptance of relocation-plus-constant syntax, not instruction variety.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gotpcrel.s`
Purpose: broad test of `@GOTPCREL` usage across immediate, memory, call/jmp indirection, syntax modes, and extended register names.

Important symbols/configuration: `.text`, `_start`; AT&T, Intel, then AT&T again with registers like `%r16/%r20/%r22/%r28`, then Intel equivalents. It covers immediate `movq $foo@GOTPCREL`, bare memory references, RIP-relative and non-RIP-relative memory forms, and indirect `call`/`jmp`.

Dependencies: depends on x86-64 ELF relocation parsing, Intel `offset foo@gotpcrel` spelling, nonstandard extended GPR names accepted by GAS, and branch-indirect syntax.

Integration role: main relocation syntax corpus for GOTPCREL handling in this testsuite subset.

Risks: some forms are odd or intentionally invalid on real hardware register sets, so this likely targets GAS register-extension features as well as relocation syntax. Without expected diagnostics/output, it is unclear which dimensions are primary.

Study notes: the file is valuable for seeing every textual way GAS accepts a GOTPCREL reference, especially the contrast between RIP-relative memory and immediate-offset forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gottpoff.s`
Purpose: test `@GOTTPOFF` TLS-related relocations in regular and three-operand `add` forms, including `{nf}` prefixed variants.

Important symbols/configuration: `.text`, `_start`; AT&T and Intel syntax blocks. It covers simple `addq`/`movq` from `foo@GOTTPOFF(%rip)`, extended registers (`r16`, `r20`), three-operand add spellings like `addq %r8, foo@GOTTPOFF(%rip), %r16`, and `{nf}` prefixed forms in both syntaxes.

Dependencies: depends on ELF TLS relocation parsing for `@GOTTPOFF`, GAS support for the newer multi-operand add syntax, and `{nf}` prefix parsing.

Integration role: relocation-plus-instruction-form regression test, likely guarding newer assembler syntax extensions interacting with TLS relocations.

Risks: this file mixes two unusual axes at once: TLS relocations and nontraditional add forms. If it fails, root cause isolation may be poor. The semantics of `{nf}` are not explained in-file.

Study notes: this is the best prompt-visible example of relocation expressions embedded in newer GAS multi-operand syntax, not just classic two-operand x86 forms.
