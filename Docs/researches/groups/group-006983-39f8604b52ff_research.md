## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-att.s`
Purpose: encode-regression test for 32-bit AT&T AVX-VNNI-INT8 forms under `llvm-mc -triple i686 ... -mattr=+avxvnniint8 --show-encoding`. Important symbols/config: six mnemonics (`vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`), XMM/YMM register forms, and varied SIB/displacement memory operands. Integration role: checks X86 MC parser/encoder and printed asm agree with `FileCheck`; risk/study note: encode-only coverage, no semantic execution, decode, or EVEX/ZMM cases.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-intel.s`
Purpose: Intel-syntax twin of the previous test, adding `-x86-asm-syntax=intel -output-asm-variant=1`. Important symbols/config: same six AVX-VNNI-INT8 mnemonics, explicit `xmmword ptr`/`ymmword ptr` sizes, and the same displacement/base/index cases. Integration role: validates Intel parser/printer parity with AT&T encodings; risk/study note: useful for syntax-layer regressions, but still only checks assembly-to-bytes.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-att.s`
Purpose: 64-bit AT&T coverage for AVX-VNNI-INT8 encoding on `x86_64`, including RIP-relative addressing. Important symbols/config: high registers (`%ymm14/%ymm13/%ymm12`), XMM/YMM variants, and 64-bit addressing forms such as `%rip`, `%r8,%rax,4`, and scaled `%rbp`. Integration role: exercises VEX prefix generation plus 64-bit ModRM/SIB handling; risk/study note: coverage is broad on addressing, but only for MC encoding and pretty-printing.

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-intel.s`
Purpose: Intel-syntax 64-bit mirror for AVX-VNNI-INT8. Important symbols/config: same instruction set, explicit `xmmword ptr`/`ymmword ptr`, and `[rip]`, `[rbp + 8*r14 + ...]`, `[2*rbp - ...]` addressing. Integration role: verifies Intel operand ordering and memory-size spelling do not alter the expected encodings; risk/study note: syntax regressions are covered, execution semantics are not.

## `sources/llvm-project/llvm/test/MC/X86/bmi-att.s`
Purpose: MC encoding test for BMI1/BMI2 instructions in AT&T syntax on x86-64. Important symbols/config: unary bit ops (`blsmsk*`, `blsi*`, `blsr*`), ternary ops (`andn*`, `bextr*`, `bzhi*`, `pext*`, `pdep*`, `mulx*`, `shlx*`, `sarx*`, `shrx*`), and immediate `rorx*`. Integration role: checks VEX-based BMI encodings for reg/reg and mem/reg forms, especially operand order for ternary instructions; risk/study note: no feature gating flags are present here, so this is purely encoder acceptance.

## `sources/llvm-project/llvm/test/MC/X86/cet-att.s`
Purpose: encode-regression coverage for CET/shadow-stack instructions in AT&T syntax. Important symbols/config: `incsspd/q`, `rdsspd/q`, `saveprevssp`, `rstorssp`, `wrssd/q`, `wrussd/q`, `clrssbsy`, `setssbsy`, `endbr64`, and `endbr32`, with absolute and indexed memory forms. Integration role: validates new instruction recognition plus exact opcode/prefix selection in MC; risk/study note: this is dense addressing coverage, but only for assembler emission, not CET runtime behavior.

## `sources/llvm-project/llvm/test/MC/X86/cfi_offset-eip.s`
Purpose: regression that `%eip` is accepted in `.cfi_offset` in 32-bit mode. Important symbols/config: `.cfi_startproc`, `.cfi_def_cfa %edx, 0`, `.cfi_offset %eip, 24`, and `.cfi_register %esp, %ecx`. Integration role: touches DWARF CFI parsing in the assembler rather than instruction encoding; risk/study note: there is no post-assembly frame-info check here, so the test mainly guards parser acceptance and non-crash behavior.

## `sources/llvm-project/llvm/test/MC/X86/check-end-of-data-region.s`
Purpose: negative test that an unterminated Mach-O `.data_region` triggers a hard assembler error. Important symbols/config: `.data_region jt32`, a single `.long`, and `not --crash llvm-mc ... -filetype=obj`. Integration role: validates object-format state tracking beyond instruction parsing; risk/study note: narrow but valuable because this is exactly the kind of malformed-region bug that can surface as a late crash.

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att-alias.s`
Purpose: alias-normalization test for AT&T `cmpccxadd` mnemonics. Important symbols/config: alternate condition-code spellings such as `cmpnbxadd`, `cmpzxadd`, `cmpnlexadd`, `cmppexadd`, etc., all checked against canonical printed names like `cmpaexadd`, `cmpexadd`, `cmpgxadd`, `cmppxadd`. Integration role: verifies parser alias tables and canonical printer output share one encoding mapping; risk/study note: only single RIP-relative memory forms are used, so alias resolution is the main focus.

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-att.s`
Purpose: exhaustive AT&T encoding test for the `cmpccxadd` family, plus a 32-bit rejection path. Important symbols/config: many condition variants, both 32-bit and 64-bit GPR forms, diverse memory addressing, and `ERROR-COUNT-193` ensuring i386 rejects all instances. Integration role: strong coverage of operand-size selection, VEX/REX handling, and 64-bit-only feature gating; risk/study note: huge matrix is good for encoder regressions, but difficult to maintain if mnemonic inventory changes.

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel-alias.s`
Purpose: Intel-syntax alias-normalization test for `cmpccxadd`. Important symbols/config: same alias/canonical pairs as the AT&T file, but using `dword ptr [rip], ecx, eax` syntax and Intel output mode. Integration role: ensures alias tables are independent of syntax front-end and that Intel printer canonicalizes to the same names; risk/study note: narrow addressing coverage by design.

## `sources/llvm-project/llvm/test/MC/X86/cmpccxadd-intel.s`
Purpose: Intel-syntax full encoding matrix for `cmpccxadd`. Important symbols/config: dword/qword memory sizes, many condition-code mnemonics, many addressing forms, and both 32-bit and 64-bit register tuples. Integration role: complements the AT&T file by validating Intel operand order, size keywords, and encoder agreement on the same opcodes; risk/study note: like the AT&T version, this is encoding-heavy and semantic-light.

## `sources/llvm-project/llvm/test/MC/X86/code16-32-64.s`
Purpose: verify mode switches with `.code64`, `.code32`, and `.code16` inside one function produce the expected encodings and disassembly. Important symbols/config: repeated `movl (%eax), %eax` under changing code modes and a final `retq`, checked across Linux, MSVC, and Mach-O targets. Integration role: tests MC layer CPU-mode state transitions and objdump interpretation; risk/study note: concise but important because code-mode state bugs easily leak across instructions.

## `sources/llvm-project/llvm/test/MC/X86/code16gcc-align.s`
Purpose: ensure alignment/nop insertion in `.code16gcc` does not split address-size and operand-size prefixes from the following instruction. Important symbols/config: `.p2align`, `.nops`, and the key `movzbl (%esi,%ebx), %ecx` expected to keep `67 66` as part of the same instruction. Integration role: exercises interaction between assembler padding logic and disassembler decoding in 16-bit GCC mode; risk/study note: guards a subtle prefix-placement bug rather than ordinary instruction encoding.

## `sources/llvm-project/llvm/test/MC/X86/code16gcc.s`
Purpose: broad `.code16gcc` behavior test for string ops, stack/control-flow ops, and prefix generation. Important symbols/config: many implicit-index instructions (`lods*`, `stos*`, `scas*`, `cmps*`, `movs*`, `outs*`, `ins*`) plus `lcalll`, `retl`, `pushfl/popfl`, `enter`, and indexed `addw`. Integration role: validates that “16-bit code with 32-bit defaults” is modeled correctly in parser/printer/encoder; risk/study note: this is a dense study file for address-size vs operand-size prefix rules.

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-cfi_def_cfa.s`
Purpose: regression that compact-unwind generation does not crash when `.cfi_def_cfa`/`.cfi_def_cfa_register` patterns appear in hand-written assembly. Important symbols/config: `SaveRegisters`/`RestoreRegisters` macros, many pushes/movdqa saves, and final `.cfi_def_cfa rsp, 8` / `.cfi_same_value rbp`. Integration role: mostly tests assembler/Mach-O unwind metadata plumbing and `__eh_frame` emission; risk/study note: comments explicitly say actual frame semantics are checked elsewhere.

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-mode-dwarf.s`
Purpose: verify unsupported unwind directives fall back from compact unwind to DWARF mode. Important symbols/config: `.cfi_escape 0x2e, 0x10` producing `DW_CFA_GNU_args_size`, and expected compact encoding `0x04000000` for both `_f` and `_g`. Integration role: checks the decision boundary between compact unwind and `.eh_frame`; risk/study note: small file, but it documents a critical fallback rule.

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-signal-frame.s`
Purpose: verify `.cfi_signal_frame` forces DWARF-mode unwind encoding instead of compact unwind. Important symbols/config: one tiny function with `.cfi_signal_frame`, expected compact encoding `0x04000000`, and CIE augmentation `"zRS"`. Integration role: ties assembler CFI parsing to Mach-O unwind-section synthesis; risk/study note: useful study case for how signal-frame semantics surface in emitted metadata.

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind.s`
Purpose: positive compact-unwind encoding test for several stack-frame shapes on Darwin. Important symbols/config: `_test0` expects stack-indirect encoding `0x03056804`, `_test1` expects stack-immediate `0x02360804`, and `_testrax` checks `pushq %rax` is treated as stack adjustment `0x02020000`. Integration role: validates mapping from CFI/prologue patterns to concrete `__compact_unwind` bitfields; risk/study note: enabled with `-emit-compact-unwind-non-canonical=true`, so it explicitly targets non-canonical but accepted forms.

## `sources/llvm-project/llvm/test/MC/X86/data-prefix-fail.s`
Purpose: cross-mode diagnostics for `data16`/`data32` prefixes. Important symbols/config: `data32 lgdt 0`, `data16 lgdt 0`, and `data16 call 0`, with expected “unsupported in 64-bit mode” and “redundant” errors depending on target mode. Integration role: tests parser+encoder rules for explicit data-size prefixes as standalone directives and as instruction prefixes; risk/study note: good reference for when prefix directives are semantic, redundant, or illegal.

## `sources/llvm-project/llvm/test/MC/X86/data-prefix16.s`
Purpose: positive 16-bit-mode check that `data32` emits `0x66` and changes `lgdt` width. Important symbols/config: object/disassembly pipeline and a standalone `data32` line. Integration role: complements the failure test by confirming legal prefix emission in code16 mode; risk/study note: minimal but precise.

## `sources/llvm-project/llvm/test/MC/X86/data-prefix32.s`
Purpose: positive 32-bit-mode check that `data16` emits `0x66` and selects `lgdtw`. Important symbols/config: disassembly expectations for both prefixed instruction and bare prefix directive. Integration role: tests assembler/disassembler agreement for explicit operand-size override in i386 mode; risk/study note: narrow regression target.

## `sources/llvm-project/llvm/test/MC/X86/data-prefix64.s`
Purpose: positive 64-bit-mode check that legal `data16` prefixing of `lgdt` works and disassembles as `lgdtq`. Important symbols/config: prefix byte `0x66` plus 64-bit absolute-address encoding. Integration role: confirms that only `data16`, not `data32`, is accepted in 64-bit mode for this case; risk/study note: targeted complement to `data-prefix-fail.s`.

## `sources/llvm-project/llvm/test/MC/X86/directive-arch.s`
Purpose: document current behavior that `.arch` directives are parsed but ignored. Important symbols/config: `.arch i286`, `.arch generic32`, feature toggles like `.avx512vl`, `.noavx512bw`, and `.sse4.2`, with `FileCheck /dev/null --implicit-check-not=.arch`. Integration role: tests the parser/printer layer, not encoding; risk/study note: comments make the limitation explicit, so future behavior changes would need test updates.

## `sources/llvm-project/llvm/test/MC/X86/directive-quad.s`
Purpose: negative relocation test for `.quad`/`.8byte` on `i386`. Important symbols/config: `.quad foo` and `.8byte foo`, both expected to fail with “unsupported relocation type”. Integration role: checks object-format relocation sizing constraints rather than instruction handling; risk/study note: very small, but catches ABI-format misuse early.

## `sources/llvm-project/llvm/test/MC/X86/disassemble-zeroes.s`
Purpose: verify `llvm-objdump`’s default behavior for skipping large zero blocks and the `-z/--disassemble-zeroes` override. Important symbols/config: `.long 0`, repeated `.quad 0`, labels `main/foo/bar`, and dual `NODISASM` vs `DISASM` expectations. Integration role: covers disassembler presentation logic on object sections, not assembler semantics; risk/study note: useful study file for zero-suppression rules around labels and non-zero separators.

## `sources/llvm-project/llvm/test/MC/X86/displacement-overflow.s`
Purpose: check hard errors for out-of-range RIP-relative displacements and warnings for truncation/shortening in 32-bit and 16-bit modes. Important symbols/config: large positive/negative displacements, `{disp8}` decorators, and optional `.code16` block under `A16`. Integration role: tests expression evaluation and operand-range validation in the encoder; risk/study note: the distinction between fatal x64 RIP overflow and warning-based signed shortening is the main rule to retain.

## `sources/llvm-project/llvm/test/MC/X86/dwarf-segment-register.s`
Purpose: verify DWARF register-number mapping for x86 segment registers differs between x86-64 and i386. Important symbols/config: `.cfi_offset` for `%cs/%ds/%ss/%es/%fs/%gs` and expected `reg50`-`reg55` vs `reg40`-`reg45` output. Integration role: tests CFI register mapping in assembler and frame dumper; risk/study note: no machine instructions are needed because the issue is pure metadata numbering.

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-got.s`
Purpose: ELF relocation test for `@GOT` on `movabs` into `%rax`. Important symbols/config: custom executable section `.GOT64`, symbols `dat`, `und`, `.GOT64`, and expected `R_X86_64_GOT64` relocations. Integration role: validates relocation kind selection for absolute-GOT references, including section-symbol references; risk/study note: narrow but ABI-relevant.

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-size.s`
Purpose: verify `@SIZE` expressions produce `R_X86_64_SIZE32`/`R_X86_64_SIZE64` relocations with correct signed addends. Important symbols/config: `foo@SIZE`, `foo@SIZE+32`, `foo@SIZE-32` in both text and data. Integration role: tests ELF relocation lowering for symbol-size references; risk/study note: good study file for how addends are preserved across relocation widths.

## `sources/llvm-project/llvm/test/MC/X86/elf-reloc-tls.s`
Purpose: broad ELF TLS relocation test spanning local-exec, initial-exec, and general-dynamic/local-dynamic forms. Important symbols/config: sections `.TPOFF`, `.GOTTPOFF`, `.GD`; relocations like `R_X86_64_GOTTPOFF`, `R_X86_64_CODE_4_GOTTPOFF`, `R_X86_64_CODE_6_GOTTPOFF`, `R_X86_64_TLSGD`, `R_X86_64_TLSLD`, `R_X86_64_DTPOFF32`; and `{nf}`-decorated forms. Integration role: validates relocation selection for multiple new instruction forms, not just classic `leaq foo@TLSGD(%rip)`; risk/study note: one of the more ABI-dense files in the set.

## `sources/llvm-project/llvm/test/MC/X86/encoder-fail.s`
Purpose: negative test that legacy high-8 registers (`ah/bh/ch/dh`) cannot be encoded when EVEX/REX/REX2 is required. Important symbols/config: both AT&T and Intel syntax cases, including explicit `{rex}` / `{rex2}` and newer instructions like `ccmpa`. Integration role: validates operand-eligibility checks before encoding; risk/study note: the failure reason is architectural encoding impossibility, not parser ambiguity.

## `sources/llvm-project/llvm/test/MC/X86/error-reloc.s`
Purpose: error-path test for applying 32-bit relocation kinds to `.quad` fields. Important symbols/config: `.quad foo@gotpcrel`, `@plt`, `@tlsld`, `@gottpoff`, `@tlsgd`, all expected to diagnose “32 bit reloc applied to a field with a different size”. Integration role: ensures relocation-width validation happens during object emission; risk/study note: precise ABI safety check.

## `sources/llvm-project/llvm/test/MC/X86/eval-fill.s`
Purpose: verify `.space` length expressions using symbol arithmetic are evaluated correctly. Important symbols/config: `foo`, `bar`, `.space 4`, and `.space 4092 - (bar - foo)` with expected `.text` size 4092. Integration role: tests generic assembler expression evaluation and section-size accounting; risk/study note: no instruction semantics involved.

## `sources/llvm-project/llvm/test/MC/X86/faultmap-section-parsing.s`
Purpose: round-trip parser test for Mach-O `__LLVM_FAULTMAPS,__llvm_faultmaps` section contents. Important symbols/config: raw bytes/words describing version, function count, function addresses, and fault/handler offsets. Integration role: driven through `llvm-objdump --fault-map-section`, so it checks consumer-side parsing of assembler-emitted binary layout; risk/study note: format-specific but directly ABI/binary-tooling relevant.

## `sources/llvm-project/llvm/test/MC/X86/fixup-cpu-mode.s`
Purpose: regression that symbol fixups remain correct even if the source switches to `.code32` after a 64-bit instruction. Important symbols/config: `sub $edata, %r12` before `.code32`, expecting disassembly `subq $0, %r12`. Integration role: tests fixup resolution independent of later parser mode changes; risk/study note: tiny file, but it guards cross-mode state leakage.

## `sources/llvm-project/llvm/test/MC/X86/fma3-att.s`
Purpose: extensive AT&T encoding matrix for FMA3 instructions. Important symbols/config: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, plus addsub/subadd variants, each in `132/213/231` orderings, XMM/YMM sizes, and reg/mem forms. Integration role: stresses VEX encoding, lane-size selection, and three-operand ordering in the MC encoder; risk/study note: large surface area but still encode-only and AT&T-only.

## `sources/llvm-project/llvm/test/MC/X86/fma4-att.s`
Purpose: AT&T encoding matrix for AMD-style four-operand FMA4 instructions. Important symbols/config: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, `vfmaddsub*`, `vfmsubadd*`, scalar and packed, XMM/YMM, and both register/memory permutations. Integration role: checks parser and encoder handling of true four-operand VEX forms, including the immediate trailing operand selector byte. Risk/study note: valuable contrast with FMA3 because operand routing rules differ materially.

## `sources/llvm-project/llvm/test/MC/X86/fp-setup-macho.s`
Purpose: confirm a minimal Mach-O function with CFI still emits an `__eh_frame` section. Important symbols/config: `.cfi_startproc`, `.cfi_def_cfa_register rsp`, `.cfi_endproc`. Integration role: tests metadata-section creation with almost no actual frame setup; risk/study note: non-crash / minimal-output regression.

## `sources/llvm-project/llvm/test/MC/X86/fred-att.s`
Purpose: AT&T encoding and mode-gating test for FRED return instructions. Important symbols/config: `erets` and `eretu`, plus a 32-bit negative path checked via `ERROR-COUNT-2`. Integration role: validates recognition of new opcodes and 64-bit-only availability; risk/study note: minimal feature smoke test.

## `sources/llvm-project/llvm/test/MC/X86/fred-intel.s`
Purpose: Intel-syntax mirror for FRED `erets`/`eretu`. Important symbols/config: `-x86-asm-syntax=intel -output-asm-variant=1` and exact opcode bytes. Integration role: ensures syntax front-end differences do not affect these zero-operand instructions; risk/study note: complements the AT&T file, but without the negative i386 coverage.

## `sources/llvm-project/llvm/test/MC/X86/gather.s`
Purpose: check assembler warnings for illegal-but-encodable register overlap in gather instructions. Important symbols/config: `vgatherdps`, `vpgatherdd`, `vpgatherqd`, `vpgatherdq`, with destination/mask/index aliases causing warnings on stderr. Integration role: tests diagnostic quality without rejecting codegen; risk/study note: a good reminder that MC sometimes emits bytes while still warning about architectural constraints.

## `sources/llvm-project/llvm/test/MC/X86/gfni-att.s`
Purpose: AT&T encoding test for GFNI scalar/vector affine transforms and multiply instructions. Important symbols/config: legacy `gf2p8affineinvqb`, `gf2p8affineqb`, `gf2p8mulb` and VEX `vgf2p8*` XMM/YMM forms, immediate byte `$7`, and rich displacement cases. Integration role: validates both legacy and VEX encodings plus memory addressing on newer crypto-like ops; risk/study note: no EVEX/ZMM or Intel-syntax coverage here.

## `sources/llvm-project/llvm/test/MC/X86/gnux32-dwarf-gen.s`
Purpose: compare DWARF assembler output for normal x86-64 ABI vs x32 ABI. Important symbols/config: same source assembled with `x86_64-pc-linux-gnu` and `x86_64-pc-linux-gnux32`, with only `addr_size` expected to differ (`0x08` vs `0x04`). Integration role: verifies target triple drives debug-info address-size selection; risk/study note: especially relevant for toolchains that support multiple ABIs on one ISA.

## `sources/llvm-project/llvm/test/MC/X86/gotpcrel_norelax.s`
Purpose: verify `@GOTPCREL_NORELAX` always emits plain `R_X86_64_GOTPCREL` relocations. Important symbols/config: many arithmetic/test/move/call/jmp forms using `%rip`-relative GOT references across 32-bit, extended, and 64-bit registers. Integration role: tests the “do not relax” spelling reaches relocation lowering consistently across instruction classes; risk/study note: ABI-level behavior, not disassembly formatting.

## `sources/llvm-project/llvm/test/MC/X86/gotpcrelx.s`
Purpose: verify relaxable `@GOTPCREL` relocations become `GOTPCRELX` variants when enabled and remain plain `GOTPCREL` when `-x86-relax-relocations=false` or certain addends/sections block relaxation. Important symbols/config: expected `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, plus a `.norelax` section with offsetted forms that must stay unrelaxed. Integration role: this is a key assembler-to-linker contract test for relocation relaxation; risk/study note: comments document subtle exceptions worth studying.

## `sources/llvm-project/llvm/test/MC/X86/hex-immediates.s`
Purpose: objdump-formatting test for `--print-imm-hex`. Important symbols/config: `movabsq`, RIP-relative `leaq`, immediate `subq`, and scaled-index `leal`. Integration role: validates presentation of immediates/displacements in disassembly rather than assembly correctness; risk/study note: small but user-visible tooling behavior.

## `sources/llvm-project/llvm/test/MC/X86/hle-att.s`
Purpose: encode smoke test for HLE standalone prefixes. Important symbols/config: zero-operand lines `xacquire` and `xrelease`, expecting raw bytes `0xf2` and `0xf3`. Integration role: checks prefix directives can stand alone in the MC stream; risk/study note: intentionally minimal.

## `sources/llvm-project/llvm/test/MC/X86/imm-comments.s`
Purpose: verify printed immediate comments handle signed limits correctly, especially min values that can trigger UB if naively negated. Important symbols/config: byte/word/dword/qword immediate moves, including `-9223372036854775808`. Integration role: tests the asm printer’s annotation path, not encoding; risk/study note: comments explicitly capture the UB hazard this regression protects against.

## `sources/llvm-project/llvm/test/MC/X86/index-operations.s`
Purpose: exhaustive cross-mode validation for implicit-index string/IO instructions and a few newer indexed-memory instructions. Important symbols/config: `lods/stos/scas/cmps/movs/outs/ins`, plus `movdir64b`, `enqcmd`, and `enqcmds`, run in x86-64, i386, and code16 modes with many valid/invalid base-register forms. Integration role: stresses address-size defaults, implicit register selection, and detailed diagnostics for base/index legality; risk/study note: this is one of the best study files for how MC models implicit-address instructions across modes.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-2.s`
Purpose: regression for Intel/AT&T syntax switching and default no-operand x87 mnemonics. Important symbols/config: `.intel_syntax`, `.att_syntax`, `mov DWORD PTR [RSP - 4], ...`, and bare `fadd/fmul/fsub/fsubr/fdiv/fdivr` expected to print as pop variants. Integration role: tests syntax-mode state and mnemonic canonicalization in the printer; risk/study note: useful when debugging unexpected x87 pretty-print output.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-32.s`
Purpose: verify Intel-syntax parser canonicalizes 16-bit address expressions regardless of term order. Important symbols/config: `lea ax, [bp+si]` and `lea ax, [si+bp]`, both printing as `leaw (%bp,%si), %ax`. Integration role: tiny parser normalization check; risk/study note: focused on front-end expression parsing, not encoding variety.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-ambiguous.s`
Purpose: negative test for ambiguous unsized Intel memory operands and misuse of `ptr`. Important symbols/config: unsized `inc/dec/mov/and/or/add/sub [eax]`, allowed pointer-sized defaults for `push/pop/call/jmp [eax]`, and diagnostics for `xmmword ptr xmm1`-style register misuse. Integration role: enforces parser rules on when memory size may be inferred and when it must be explicit; risk/study note: essential reference for Intel-syntax ambiguity policy.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-bitwise-ops.s`
Purpose: regression for Intel-expression parsing of textual bitwise/arithmetic operators. Important symbols/config: `or/and/xor/not/shl/shr/mod` in mixed case, with precedence-sensitive examples inside instruction immediates. Integration role: exercises `ParseIntelExpr` rather than instruction encoding; risk/study note: this file is mostly about expression grammar and operator precedence, which is easy to regress independently of ISA work.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-branch.s`
Purpose: distinguish direct vs indirect branch parsing in Intel syntax and validate `offset` restrictions. Important symbols/config: `call/jmp direct_branch`, bracketed memory-indirect forms, explicit `dword ptr`/`qword ptr`, and error cases for `offset` in unconditional branches on 32-bit. Integration role: tests parser lowering of ambiguous branch operands and mode-specific defaults; risk/study note: comments make the intended direct/indirect heuristics explicit.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-directional-label.s`
Purpose: verify numeric directional labels like `1f` work under Intel syntax on Darwin. Important symbols/config: `.intel_syntax`, `jge 1f`, and expected temp label `Ltmp0` in output. Integration role: parser/printer integration for label resolution, not encoding novelty; risk/study note: small historical regression (`rdar://14961158`).

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-displacement-overflow.s`
Purpose: Intel-syntax mirror of displacement overflow/truncation tests. Important symbols/config: RIP-relative out-of-range errors, 32-bit shortening warnings, `{disp8}` decorators, and optional `.code16` cases. Integration role: confirms Intel expression parsing feeds the same range-checking logic as AT&T syntax; risk/study note: mostly useful when debugging syntax-front-end parity.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-encoding.s`
Purpose: broad Intel-syntax encoding spot-check suite. Important symbols/config: imm8-sign-extension on `xor/or/cmp/add/adc/sbb`, HLE `acquire/release lock`, `pushf/popf` width variants, short self-jump, `cmpltps` alias lowering, `ret/retf`, and `.set FOO, 2` used in both immediate and indexed forms. Integration role: cross-checks Intel parser, alias handling, and exact emitted bytes on representative instructions; risk/study note: mixed-content regression basket rather than one narrowly scoped feature test.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-error.s`
Purpose: collect parser diagnostics for unsupported syntax modes and malformed Intel operands. Important symbols/config: rejected `.intel_syntax prefix` and `.att_syntax noprefix`, symbol-vs-register confusion, bad `rip` usage, invalid scale/address expressions, malformed brackets, and invalid `ptr` uses. Integration role: front-end robustness test for error paths; risk/study note: especially useful for understanding intentional incompatibilities with gas.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-expr.s`
Purpose: regression that Intel-expression parsing reports a clean error at end-of-statement. Important symbols/config: minimal label plus dangling `i-` expression. Integration role: isolates `ParseIntelExpr` EOF handling rather than instruction logic; risk/study note: tiny parser-only guard.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-hex.s`
Purpose: verify Intel MASM-style hexadecimal literals with `h/H` suffix parse correctly under `-masm-integers`. Important symbols/config: cases like `10h`, `0fh`, `0a2h`, `2a2h`, and equivalent C-style hex literals. Integration role: parser/constant-folding test; risk/study note: good study file for accepted Intel numeric spellings.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-basereg.s`
Purpose: diagnostic test for mismatched base/index register widths in Intel address expressions. Important symbols/config: `lea rax, [rdi + edx]` expected to fail because the base is 64-bit and the index is not. Integration role: validates address-expression type checking before encoding; risk/study note: one-rule regression, clearly isolated.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-scale.s`
Purpose: diagnostics for illegal Intel address scales, especially negative scales. Important symbols/config: scales `64/32/16`, explicit `*-8`, `-1*rdx`, and several forms checked for caret placement in the emitted error. Integration role: parser validation plus source-location quality for Intel expressions; risk/study note: strong emphasis on diagnostics, not codegen.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-movabs-large.s`
Purpose: verify Intel `mov` to/from absolute memory selects `movabs` only when the address cannot be represented as a sign-extended 32-bit absolute. Important symbols/config: large `0x1234567890` addresses that must use `a0/a1/a2/a3`-style `movabs`, smaller `0x12345678` addresses that must remain normal ModRM absolute, and threshold/sign-extension tests around `0x80000000`. Integration role: checks parser/encoder decision logic for one of the trickier Intel-syntax special cases; risk/study note: directly relevant to binary compatibility and code size.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-parentheses.s`
Purpose: regression around nested parentheses/brackets in Intel expressions. Important symbols/config: invalid `[(label + rsi) + rip]` and valid `[(rax + rdi) + 1]`. Integration role: parser-only expression-structure test; risk/study note: helpful for understanding where symbol+register combinations stop being encodable addresses.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-ptr-sized.s`
Purpose: verify unsized Intel memory operands default to pointer-sized forms for branch/stack/system instructions, with mode dependence. Important symbols/config: `push/call/pop/jmp [eax]`, `lgdt/lidt/sgdt/sidt [eax]`, then `.code16` equivalents changing from `l` to `w` forms. Integration role: tests instruction-specific size inference policy in the Intel parser; risk/study note: complements the ambiguity test by documenting the intentional exceptions.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-quote-reserved.s`
Purpose: ensure Intel-syntax output quotes symbol names that would otherwise collide with registers, size keywords, or expression operators, while AT&T output stays unquoted. Important symbols/config: direct `call` to symbols named `rsi`, `byte`, `and`, etc., round-tripped through both Intel and AT&T syntax printers, plus disassembly checks that calls remain direct. Integration role: this is printer-focused but ABI-relevant because misquoting would change meaning on reassembly; risk/study note: especially important for round-trip stability.

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-unsized-memory.s`
Purpose: verify the Intel parser can infer unsized memory operands when the instruction/register context is unambiguous. Important symbols/config: plain `mov [rax], al/ax/eax/rax`, `movdqa [rax], xmm0`, `vmovdqa [rax], ymm0`, `vaddps zmm1, zmm1, [rax]`, and `lea r9d, [r15d+1]`. Integration role: tests successful size deduction rather than ambiguity rejection; risk/study note: comments note a deliberate limit around 80-bit/xword memory, which is the key boundary to remember.
