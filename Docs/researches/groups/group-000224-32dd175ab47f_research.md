## `sources/binutils-gdb/gas/testsuite/gas/epiphany/allinsn.s`
Purpose: exhaustive positive Epiphany instruction corpus covering branch, jump/call, load/store, postmodify/index/displacement addressing, conditional moves, special-register moves, integer/FP ALU, traps, and a few regression cases (`negative displacement`, `bitr`). Symbols/config: sentinel data/text symbols `foodata` and `footext`, many `.global` labels named `*16` vs non-`16` to force 16-bit and wider encodings, plus repeated `.text` switches. Dependencies/integration: drives the gas Epiphany parser, operand checker, relocation emitter, and encoding/relaxation chooser. Risks/study: labels are test anchors rather than real routines; mixed code/data branch targets and boundary immediates are the important coverage points.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/badpostmod.s`
Purpose: negative Epiphany postmodify test focused on illegal destination/base/writeback combinations. Symbols/config: single entry `postmod`; comments mark expected `ERROR` vs `ok` cases for `ldr`, `ldrd`, `ldrb`, `strb`, `strd`. Dependencies/integration: validates backend operand aliasing rules, especially cases where the base register is also an implicit destination. Risks/study: semantics depend on diagnostics, not output bytes.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/badrelax.s`
Purpose: regression/negative test for branch relaxation interacting with an arithmetic expression relocation (`1b-xxx`). Symbols/config: label `xxx`, local label `1`, and `bl` followed by `sub r0,r0,1b-xxx`. Dependencies/integration: exercises expression folding and reloc classification after a relaxable branch. Risks/study: the interesting part is that the subtract immediate references a local span, not the branch itself.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/branch_lit.s`
Purpose: minimal branch-literal boundary test. Symbols/config: single `beq 256`. Dependencies/integration: checks whether the backend accepts and encodes a raw branch displacement at/near a range boundary. Risks/study: no labels or section setup, so this is purely operand-range coverage.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/nop.s`
Purpose: alignment/fill behavior test rather than a normal instruction program. Symbols/config: uses `idle`, `.p2align 3`, then more `idle`. Dependencies/integration: checks how the Epiphany backend and generic assembler pad aligned text and whether inserted fill interacts with executable instructions. Risks/study: file name says `nop`, but the visible opcode is `idle`; alignment behavior is the real target.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/regression.s`
Purpose: hand-written self-checking Epiphany regression program that initializes registers, exercises branches, memory ops, shifts, logic, moves, special-register transfers, and pass/fail traps. Symbols/config: macros `FAIL`, `PASS`, `VERIFY`; constants `TABLE`, `RZ`; control-flow labels like `BRANCH1`, `NEXT`, `FUNCTION`; success/failure signaled with `trap 3`. Dependencies/integration: useful as an ISA-level behavioral smoke test for assembly syntax and simulator/runtime expectations. Risks/study: `VERIFY` mutates its first operand via `sub`, and `MOVTFLAB` branches back to itself on equality, creating an intentional or accidental loop rather than linear progress.

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/sample.s`
Purpose: compact positive sample that covers most Epiphany instruction families through macros instead of exhaustive operand matrices. Symbols/config: macros `test`, `test3i`, `test3`, `testmem`, `testmov`; base symbols `foodata` and `footext`. Dependencies/integration: useful as a readable parser/encoder smoke test and as documentation of accepted syntax forms. Risks/study: macro expansion hides exact emitted instruction count; coverage is broad but not boundary-oriented like `allinsn.s`.

## `sources/binutils-gdb/gas/testsuite/gas/fr30/allinsn.s`
Purpose: broad FR30 acceptance corpus spanning ALU, bit ops, shifts, load/store variants, branches with and without delay slots, coprocessor ops, block move, and interrupt/control instructions. Symbols/config: `foodata`, `footext`, and a `.global` label per mnemonic; delay-slot variants use `:d`/`:D`; immediate-width syntax includes `ldi:8`, `ldi:20`, `ldi:32`. Dependencies/integration: stresses parser, register classes, addressing modes, special registers, and delay-slot encoding. Risks/study: `.global bandh` is followed by label `nadh:`, so symbol/label mismatch is visible and may be intentional to test assembly robustness rather than linkage cleanliness.

## `sources/binutils-gdb/gas/testsuite/gas/frv/allinsn.s`
Purpose: very large FR-V positive instruction inventory covering integer, FP, media, condition-code, branch, load/store, cache/TLB, control, and system-register instructions. Symbols/config: `foodata`, `footext`, one `.global` anchor per mnemonic, and extensive use of `icc0`, `fcc0`, `cc0`, `psr`, `cpr0`, `fr0`. Dependencies/integration: drives the FR-V backend’s operand typing, conditional-form parsing, coprocessor/media encodings, and special register namespaces. Risks/study: many zero-body instructions are present only to assert syntax acceptance; link/runtime semantics are secondary.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fdpic.s`
Purpose: relocation test for FR-V FDPIC/GOT/function-descriptor syntax. Symbols/config: entry `foo`; reloc operators `gprel12`, `got12`, `gotlo/gothi`, `gotfuncdesc*`, `gotoff*`, `gotofffuncdesc*`; data symbols `bar`, `baz`; `.picptr funcdesc(foo)`. Dependencies/integration: validates relocation parsing and section placement across `.text`, `.rodata`, and `.sdata`. Risks/study: this is ABI-tooling-focused rather than instruction-focused.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr405-insn.s`
Purpose: focused positive test for FR405-only DSP/media instructions. Symbols/config: exercises `smu`, `smass`, `smsss`, `slass`, `scutss`, `addss`, `subss`. Dependencies/integration: confirms opcode table gating for the FR405 subset. Risks/study: tiny file, so failures usually indicate target-feature masking rather than generic parser issues.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr450-insn.s`
Purpose: FR450-specific instruction acceptance and operand-boundary coverage. Symbols/config: tests `lrai`, `lrad`, `tlbpr`, and several media ops with edge registers/immediates (`gr31`, `fr30`, `#63`). Dependencies/integration: validates target-specific opcode enablement and immediate-range checks. Risks/study: many operands are chosen at extremes, so failures often point to encoding-field width bugs.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr450-media-issue.s`
Purpose: hazard/packing regression for FR450 media instruction classes `M1`..`M6`. Symbols/config: comments explicitly mark first-packet class and whether the following instruction should be `ok` or `error`; `.p` packetized forms are central. Dependencies/integration: tests scheduler/packet-compatibility validation inside the assembler, not just opcode parsing. Risks/study: correctness depends on emitted diagnostics matching media pairing rules.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr450-spr.s`
Purpose: special-register namespace coverage for FR450 `movgs`. Symbols/config: long list of SPR names (`psr`, `pcsr`, `hsr0`, `epcr0`, `ear15`, `timerd`, `dbmr11`, etc.) with comments showing numeric encodings. Dependencies/integration: validates symbolic SPR lookup and encoding mapping. Risks/study: this is effectively a golden name table; mismatches usually mean register database regressions.

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr550-pack1.s`
Purpose: small packetization test for FR550 conditional FP move packing. Symbols/config: `.p` forms of `cfmovs` versus one non-packed `cfmovs`. Dependencies/integration: checks whether packet suffix handling and class restrictions are preserved for FR550. Risks/study: minimal coverage, so it is best read as a targeted regression.

## `sources/binutils-gdb/gas/testsuite/gas/frv/immediates.s`
Purpose: regression for sign-extension handling of FR-V immediate expressions on 64-bit hosts. Symbols/config: `setlos #0xffffe000, gr3` and `sethi.p %hi(~(0x80000000 | 0x40000000)), gr4`. Dependencies/integration: exercises expression folding and host-width independence. Risks/study: no runtime meaning; this is purely about constant evaluation correctness.

## `sources/binutils-gdb/gas/testsuite/gas/frv/reloc1.s`
Purpose: relocation test for `call`/`bra` against local, same-section, other-section, and undefined targets. Symbols/config: labels `begin`, `f1`, `f2`, undefined `f3`, plus a `.gnu.linkonce.t.test` section with `beginx`. Dependencies/integration: stresses text relocation generation and section-relative handling. Risks/study: undefined `f3` is intentional coverage for reloc emission rather than a missing symbol bug.

## `sources/binutils-gdb/gas/testsuite/gas/ft32/insn.s`
Purpose: macro-driven FT32 positive corpus covering ternary ALU, compare/test, loads/stores, jumps/calls, stack ops, address loads, constants, and string/stream instructions. Symbols/config: macros `TERNARY`, `RegUImm`, `CMPOP`; data label `dalabel`; text label `pmlabel`. Dependencies/integration: good backend smoke test for operand classes, size suffixes (`.l/.s/.b`), and label/immediate addressing. Risks/study: macro expansion is dense; boundary constants are more important than control flow.

## `sources/binutils-gdb/gas/testsuite/gas/ft32/insnsc.s`
Purpose: dense FT32 instruction-selection/compression corpus with many specific register/immediate combinations, likely generated from encoding search results. Symbols/config: no labels beyond section start; repeated `add/sub/and/or/bins/ldi/sti/ldk/cmp/btst` patterns target particular encoding windows. Dependencies/integration: probes short-form selection, immediate range partitioning, and register-dependent encoding choices. Risks/study: readability is low by design; treat it as a golden operand matrix.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oa-no-gnu-attribute-directive.s`
Purpose: minimal parser/feature test for the `.gnu_attribute` directive. Symbols/config: single directive `.gnu_attribute 0, 1`. Dependencies/integration: checks assembler support or rejection path for GNU object attributes. Risks/study: meaning depends entirely on harness expectations, not emitted code.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oa-no-gnu-subsection-directive.s`
Purpose: minimal parser/feature test for `.gnu_subsection`. Symbols/config: single directive `.gnu_subsection gnu_foo_1, optional, ULEB128`. Dependencies/integration: validates subsection declaration syntax and keyword parsing. Risks/study: no attributes are attached here; it isolates subsection parsing.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-failures-1.s`
Purpose: negative coverage for OAV2 GNU-attributes parsing, typing, duplicate-key rules, subsection declaration rules, and comma/keyword errors. Symbols/config: symbolic constants for encodings; mixed `.gnu_attribute`, `.gnu_subsection`, and `.aeabi_attribute` misuse. Dependencies/integration: tests parser diagnostics and semantic validation for attribute subsections. Risks/study: comments are the test oracle; no executable output is the goal.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-interleaved-subsections.s`
Purpose: positive test that attributes can be emitted while switching back and forth among multiple GNU attribute subsections. Symbols/config: subsections `gnu_abi`, `gnu_feature_and_bits`, and `foo_1`; repeated `.gnu_attribute` writes after subsection switches. Dependencies/integration: validates subsection state tracking and attribute routing. Risks/study: same keys recur across subsections intentionally; per-subsection isolation is the main point.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-subsection-parsing.s`
Purpose: positive parser coverage for subsection declaration forms using literals, identifiers, symbols, and omitted parameters when reopening existing subsections. Symbols/config: constants `ATTR_TYPE_*` and `SUBSEC_*`; subsections `foo_01`..`foo_10`. Dependencies/integration: checks canonicalization of `required/optional` and `uleb128/ntbs`. Risks/study: this is declaration-state coverage rather than attribute-value coverage.

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-success-1.s`
Purpose: positive end-to-end OAV2 attribute emission example with multiple subsections and both numeric and string payloads. Symbols/config: constants for attribute types and tags; subsections `foo_1`, `gnu_foo_1`, `gnu_foo_2`, `gnu_foo_3`, `gnu_testing_foo_MERGE_AND`. Dependencies/integration: validates attribute typing, expression evaluation, named tags, and subsection reuse. Risks/study: mixed comment style and symbolic names imply this file doubles as documentation of intended directive syntax.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsub.s`
Purpose: base H8/300 add/sub opcode coverage. Symbols/config: label `h8300_add_sub`; byte/word add/sub, `adds/subs`, and carry forms `addx/subx`. Dependencies/integration: tests default H8/300 ISA without extended-width forms. Risks/study: only narrow operand set; variant files add the important width differences.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsubh.s`
Purpose: H8/300H add/sub coverage with 16-bit and 32-bit forms enabled. Symbols/config: `.h8300h`; adds `add.l/sub.l` and `adds/subs #4,er*`. Dependencies/integration: confirms architecture-mode gating of extended register/immediate widths. Risks/study: compare directly with `addsub.s` to see what `.h8300h` unlocks.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsubrxcheck.s`
Purpose: small real function `_main` used as a regression around stack-pointer arithmetic and RX/addressing checks. Symbols/config: `.global _main`, prologue/epilogue with `r6/r7`, `.size`, `.end`. Dependencies/integration: exercises ordinary code generation patterns instead of isolated mnemonics. Risks/study: because it is real control flow, syntax or size regressions may show up differently than in one-line opcode tests.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsubs.s`
Purpose: H8/300S add/sub coverage mirroring the H8/300H file. Symbols/config: `.h8300s`; same instruction families and extended widths. Dependencies/integration: validates that the S variant accepts the same arithmetic surface where expected. Risks/study: useful mainly for architecture-mode comparison.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1.s`
Purpose: base H8/300 bit-operation coverage for `band`, `bclr`, `biand`, and `bild`. Symbols/config: register, register-indirect, and absolute `:8` memory forms. Dependencies/integration: tests bit instruction parsing on the base ISA. Risks/study: memory-width/address-size expansion is left to the `h` and `s` variants.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1h.s`
Purpose: H8/300H version of the first bit-op group. Symbols/config: `.h8300h`; `@er0` replaces narrow base-register memory syntax. Dependencies/integration: checks 32-bit address-register acceptance for the same mnemonics. Risks/study: mostly a mode-gating mirror of `bitops1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1s.s`
Purpose: H8/300S bit-op coverage with wider absolute address forms. Symbols/config: `.h8300s`; adds `@128:16` and `@65536:32`. Dependencies/integration: validates absolute address-size selection in addition to opcode parsing. Risks/study: the progression `:8/:16/:32` is the key boundary coverage.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops2.s`
Purpose: base H8/300 coverage for `bior`, `bist`, `bixor`, and `bld`. Symbols/config: register, indirect, and absolute `:8` forms. Dependencies/integration: another bit-manipulation parser matrix for the base core. Risks/study: narrow by design; compare against `bitops2s.s` for absolute-address expansion.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops2h.s`
Purpose: H8/300H coverage for the second bit-op group. Symbols/config: `.h8300h`; uses `@er0` memory operands. Dependencies/integration: confirms addressing mode expansion under H mode. Risks/study: no new mnemonics relative to base, only mode-enabled forms.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops2s.s`
Purpose: H8/300S version of the second bit-op group with `:8/:16/:32` absolute memory forms. Symbols/config: `.h8300s`; same mnemonic set as base/H. Dependencies/integration: checks address-width parsing and encoding. Risks/study: absolute-address coverage is the main differentiator.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops3.s`
Purpose: base H8/300 coverage for `bnot` and `bset`, both immediate-bit and register-bit variants. Symbols/config: register, indirect, and `:8` absolute targets. Dependencies/integration: exercises forms where the bit selector may come from a register. Risks/study: register-bit vs immediate-bit syntax is the main contrast.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops3h.s`
Purpose: H8/300H variant of `bnot`/`bset` tests. Symbols/config: `.h8300h`; indirect memory via `@er0`. Dependencies/integration: validates extended address-register forms. Risks/study: mostly mode-gating coverage.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops3s.s`
Purpose: H8/300S variant of `bnot`/`bset` with larger absolute addresses. Symbols/config: `.h8300s`; includes `@64:8`, `@128:16`, `@65536:32`. Dependencies/integration: tests address-size-aware encoding. Risks/study: good companion to `bitops1s.s` and `bitops2s.s` for absolute operand behavior.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops4.s`
Purpose: base H8/300 coverage for `bor`, `bst`, `btst`, and `bxor`. Symbols/config: immediate-bit and register-bit tests, register/indirect/absolute `:8` targets. Dependencies/integration: rounds out the bit-op family for the base ISA. Risks/study: `btst` is tested in both immediate and register selector forms.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops4h.s`
Purpose: H8/300H version of the fourth bit-op group. Symbols/config: `.h8300h`; `@er0` replaces narrow indirect addressing. Dependencies/integration: mode-enabled addressing coverage. Risks/study: otherwise mirrors `bitops4.s`.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops4s.s`
Purpose: H8/300S version of the fourth bit-op group with expanded absolute addressing. Symbols/config: `.h8300s`; includes `:8/:16/:32` absolute targets for all mnemonics. Dependencies/integration: checks absolute address parser/encoder boundaries. Risks/study: consistent with the other `*s.s` bit-op suites.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/branch-elf.s`
Purpose: base H8 ELF branch/jump/subroutine-call syntax coverage, including vector-indirect jumps. Symbols/config: `.section zpage`, `vector`, label `h8300_branches`, `jmp/jsr @@vector:8`. Dependencies/integration: tests relocation/emission for direct, register-indirect, and memory-vector control flow. Risks/study: `zpage` and `@@...:8` are ABI/addressing details, not generic assembly style.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/branchh-elf.s`
Purpose: H8/300H ELF branch/jump coverage with explicit short/long branch suffixes. Symbols/config: `.h8300h`; `bsr ...:8` and `bsr ...:16`, plus `@er0` and `@@16:8`. Dependencies/integration: validates width-qualified branch syntax in H mode. Risks/study: direct comparison with base and S variants shows how suffix qualification changes.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/branchs-elf.s`
Purpose: H8/300S ELF branch/jump coverage mirroring the H file. Symbols/config: `.h8300s`; same `:8/:16` `bsr` forms and `@er0`. Dependencies/integration: architecture-mode regression for control-transfer syntax. Risks/study: mostly parity coverage.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/cbranch.s`
Purpose: base H8 conditional-branch mnemonic inventory. Symbols/config: label `h8300_cbranch`; includes all common conditions from `bra` through `ble`. Dependencies/integration: tests branch mnemonic table and label relocations. Risks/study: every branch targets the current label, so displacement is trivial; mnemonic acceptance is the target.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/cbranchh.s`
Purpose: H8/300H conditional-branch inventory with both `:8` and `:16` target-size suffixes. Symbols/config: `.h8300h`; same branch set repeated twice. Dependencies/integration: validates short/long conditional branch encoding selection. Risks/study: good boundary file for suffix parsing.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/cbranchs.s`
Purpose: H8/300S counterpart to the H conditional-branch test. Symbols/config: `.h8300s`; same `:8/:16` duplication. Dependencies/integration: checks control-transfer syntax under S mode. Risks/study: parity/regression coverage.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/cmpsi2.s`
Purpose: real libgcc helper implementation for 32-bit compare on H8/300, not just a mnemonic sampler. Symbols/config: `___cmpsi2`, local labels `.L2`..`.L5`, word compares over `r0`..`r3`, returns constants in `r0`. Dependencies/integration: useful for testing ordinary control flow, comparisons, and calling-convention-friendly assembly. Risks/study: branch structure suggests a three-way compare helper; understanding return codes is more useful here than raw opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/compare.s`
Purpose: base H8 compare opcode coverage. Symbols/config: `cmp.b` immediate/register and `cmp.w` register form. Dependencies/integration: minimal parser test for compare mnemonics on the narrow ISA. Risks/study: extended immediate/long forms live only in variant files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/compareh.s`
Purpose: H8/300H compare coverage with 16-bit immediate and 32-bit compare forms. Symbols/config: `.h8300h`; `cmp.w #32`, `cmp.l #64`, and register-register long compare. Dependencies/integration: checks mode-gated operand widths. Risks/study: straightforward extension of the base file.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/compares.s`
Purpose: H8/300S compare coverage matching H-mode forms. Symbols/config: `.h8300s`; same byte/word/long combinations. Dependencies/integration: parity test for extended compare encodings. Risks/study: mostly architecture gating.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/decimal.s`
Purpose: base H8 decimal-adjust mnemonic coverage. Symbols/config: `daa` and `das` on `r0l`. Dependencies/integration: confirms presence of BCD adjust instructions. Risks/study: tiny file; failures indicate mnemonic table regressions.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/decimalh.s`
Purpose: H8/300H decimal-adjust coverage. Symbols/config: `.h8300h`; same `daa/das`. Dependencies/integration: mode parity check. Risks/study: no width variation here.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/decimals.s`
Purpose: H8/300S decimal-adjust coverage. Symbols/config: `.h8300s`; same pair of mnemonics. Dependencies/integration: parity/regression file. Risks/study: trivial but useful for feature masking.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/divmul.s`
Purpose: base H8 unsigned divide/multiply opcode coverage. Symbols/config: `divxu` and `mulxu` with byte source / word destination behavior. Dependencies/integration: tests legacy arithmetic mnemonics. Risks/study: signed and width-qualified variants appear only in H/S files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/divmulh.s`
Purpose: H8/300H multiply/divide coverage with signed/unsigned and byte/word forms. Symbols/config: `.h8300h`; `divxu.b/.w`, `divxs.b/.w`, `mulxu.b/.w`, `mulxs.b/.w`. Dependencies/integration: validates suffix parsing and extended destination register classes (`er1`). Risks/study: width suffix is the main feature under test.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/divmuls.s`
Purpose: H8/300S multiply/divide coverage, textually identical to the H file. Symbols/config: directive is `.h8300h` in the visible snippet despite the filename, which is likely intentional regression material or a copy/paste artifact. Dependencies/integration: still tests signed/unsigned width-qualified forms. Risks/study: the mode/file-name mismatch is the notable detail.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/extendh.s`
Purpose: H8/300H sign/zero-extension coverage. Symbols/config: `.h8300h`; `exts.w`, `exts.l`, `extu.w`, `extu.l`. Dependencies/integration: checks unary width-changing ops and long-register availability. Risks/study: pure mode-enabled instruction presence.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/extends.s`
Purpose: H8/300S sign/zero-extension coverage. Symbols/config: `.h8300s`; same instruction set as H mode. Dependencies/integration: parity test for extension ops. Risks/study: none beyond architecture gating.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/ffxx1-elf.s`
Purpose: small embedded-style H8 program using fixed `0xffxx` I/O addresses, reset vector setup, and a looping LED-like output pattern. Symbols/config: `.equ` for `p6ddr`, `p6dr`, `seed`; `.org` layout for reset vector and `main`; branch suffixes `:8`. Dependencies/integration: mixes absolute address encoding, vectors, branches, and rotation in a realistic ELF-ish layout. Risks/study: comments imply this is also a regression for `@0xffbb:8` absolute-memory encoding.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_disp2.s`
Purpose: H8SX displacement-size selection regression. Symbols/config: `.h8300sx`; `add.b/.w/.l #2,@(disp,er0)` with comments `L_2`, `L_16`, `L_32`, plus symbol `foo`. Dependencies/integration: tests whether displacement magnitude/alignment picks the correct short, 16-bit, or 32-bit encoding. Risks/study: the comments are the real oracle.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_mov_imm.s`
Purpose: exhaustive H8SX immediate-move matrix into registers and many memory/addressing forms, including symbol relocations and boundary immediates. Symbols/config: `.h8300sx`, local `.L1`, global `bar`, implicit `foo`; byte/word/long moves; indirect, pre/post inc/dec, indexed, absolute, and register-indexed destinations. Dependencies/integration: major parser/relocation/encoding stress test for immediate-to-memory handling. Risks/study: symbol/immediate mixing is the critical coverage point, especially absolute `@0xffff8000` vs `@0x18000` and small immediates like `#-1`, `#0x100`.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_rtsl.s`
Purpose: syntax coverage for H8SX `rts/l` register-list operands. Symbols/config: `.h8300sx`; tests single regs, parenthesized regs, ranges like `er5-er6`, and grouped forms `(er1-er4)`. Dependencies/integration: validates nontrivial operand grammar rather than instruction semantics. Risks/study: range/list parsing is the only real content.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/incdec.s`
Purpose: base H8 increment/decrement coverage. Symbols/config: `dec r0l`, `inc r0l`. Dependencies/integration: confirms narrow unary inc/dec mnemonics. Risks/study: width-qualified and count-qualified variants are elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/incdech.s`
Purpose: H8/300H inc/dec coverage with byte/word/long forms and `#1/#2` counts. Symbols/config: `.h8300h`; `dec.w`, `dec.l`, `inc.w`, `inc.l`. Dependencies/integration: checks count operand parsing and wide-register support. Risks/study: count is encoded, not macro-expanded.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/incdecs.s`
Purpose: H8/300S inc/dec coverage matching H mode. Symbols/config: `.h8300s`; same count/width forms. Dependencies/integration: parity test. Risks/study: none beyond architecture masking.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/logical.s`
Purpose: base H8 logical/negation instruction coverage. Symbols/config: `and/or/xor`, CCR forms `andc/orc/xorc`, and unary `neg/not`. Dependencies/integration: tests both general-register and condition-code-register operand classes. Risks/study: only byte/word base forms exist here.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/logicalh.s`
Purpose: H8/300H logical coverage with byte/word/long widths. Symbols/config: `.h8300h`; width-qualified `and/or/xor/neg/not`, plus CCR control forms. Dependencies/integration: validates size suffix parsing and long-register variants. Risks/study: wider forms are the differentiator from base mode.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/logicals.s`
Purpose: H8/300S logical coverage, extending H mode with `exr` control-register operations. Symbols/config: `.h8300s`; includes `andc/orc/xorc` against both `ccr` and `exr`. Dependencies/integration: tests extra privileged/control register namespace in S mode. Risks/study: `exr` availability is the main architecture-specific point.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/macs.s`
Purpose: H8/300S MAC instruction coverage. Symbols/config: `.h8300s`; `clrmac`, `ldmac`, `mac @er4+,@er5+`, `stmac`. Dependencies/integration: validates MAC register names `mach/macl` and multiply-accumulate syntax. Risks/study: short but architecture-specific.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/misc.s`
Purpose: base H8 miscellaneous instruction coverage. Symbols/config: `eepmov`, `ldc/stc` with `ccr`, `movfpe`, `movtpe`, `nop`, `rte`, `rts`, `sleep`. Dependencies/integration: touches control-register moves, peripheral transfer, and core control flow. Risks/study: many instructions are privileged or environment-specific, but the file is only about assembly acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/misch.s`
Purpose: H8/300H miscellaneous/control instruction coverage with richer `ldc/stc` addressing. Symbols/config: `.h8300h`; `eepmov.b/.w`, many `ldc.w` and `stc.w` forms using `@er0`, displacement, autoinc/autodec, and symbol addresses. Dependencies/integration: tests privileged register transfer syntax plus 16/24-bit absolute forms. Risks/study: address-size suffixes on symbol references are important.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/miscs.s`
Purpose: H8/300S miscellaneous/control coverage extending H mode with `exr`. Symbols/config: `.h8300s`; `ldc/stc` to both `ccr` and `exr`, 16/32-bit addressed forms, `eepmov.*`, `sleep`, `rte`, `rts`. Dependencies/integration: validates S-mode control-register namespace and addressing breadth. Risks/study: compare with `misch.s` to isolate `exr` and `:32` additions.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/mov32bug.s`
Purpose: regression for large signed expression handling in `mov.l` immediate assembly. Symbols/config: `.h8300h`; global `_a`; instruction `mov.l #_a-2000000000,er2`. Dependencies/integration: exercises expression range/relocation handling for long immediates. Risks/study: intentionally pathological constant arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movb.s`
Purpose: base H8 byte-move coverage across register, immediate, indirect, displacement, autoinc/autodec, and absolute addressing. Symbols/config: label `h8300_movb`; uses `@16:8` and symbol absolute references. Dependencies/integration: core load/store syntax matrix for byte size. Risks/study: variant files expand address/register width rather than mnemonic set.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movbh.s`
Purpose: H8/300H byte-move coverage with `@er1` and 24-bit symbol/displacement forms. Symbols/config: `.h8300h`; adds `@(32:24,er1)` and `@symbol:24`. Dependencies/integration: tests address-size expansion under H mode. Risks/study: direct counterpart to `movb.s`.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movbs.s`
Purpose: H8/300S byte-move coverage with full 32-bit address forms. Symbols/config: `.h8300s`; `@(32:32,er1)` and `@symbol:32`. Dependencies/integration: checks widest address form acceptance. Risks/study: compare with H file to see `:24` vs `:32` distinction.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movlh.s`
Purpose: H8/300H long-move coverage. Symbols/config: `.h8300h`; register, immediate, indirect, displacement, autoinc/autodec, and 16/24-bit absolute forms. Dependencies/integration: tests 32-bit data movement under H mode. Risks/study: no register-indexed addressing here; this is a simpler matrix than H8SX files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movls.s`
Purpose: H8/300S long-move coverage. Symbols/config: `.h8300s`; same forms as H, with `:32` absolute/displacement addresses. Dependencies/integration: validates S-mode 32-bit address syntax. Risks/study: parity/regression file.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movw.s`
Purpose: base H8 word-move coverage. Symbols/config: `mov.w` across register, immediate, indirect, displacement, autoinc/autodec, and symbol absolute. Dependencies/integration: core 16-bit load/store parser coverage. Risks/study: narrower address model than H/S variants.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movwh.s`
Purpose: H8/300H word-move coverage with extended addressing. Symbols/config: `.h8300h`; `@(32:24,er1)` and `@symbol:24` included. Dependencies/integration: checks H-mode address expansion for 16-bit data moves. Risks/study: straightforward mirror of `movbh.s` at word width.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/movws.s`
Purpose: H8/300S word-move coverage with 32-bit addresses. Symbols/config: `.h8300s`; `@(32:32,er1)` and `@symbol:32`. Dependencies/integration: widest-address counterpart of `movw.s`. Risks/study: no extra mnemonics, only addressing breadth.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/multiples.s`
Purpose: H8/300S multiple-register transfer coverage. Symbols/config: `.h8300s`; `ldm.l @sp+,er*-er*` and `stm.l er*-er*,@-sp` with several range lengths/positions. Dependencies/integration: tests register-range grammar and stack-oriented multiple transfer encodings. Risks/study: range endpoints are the interesting boundary values.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/pr3134.s`
Purpose: regression for a specific assembler bug (`pr3134`) involving `mov` with explicit `0:32` displacement. Symbols/config: `.h8300s`; `mov er0, @(0:32,er0)` followed by raw `.byte` sequences, likely expected encodings. Dependencies/integration: combines symbolic assembly with byte-level oracle data. Risks/study: the embedded bytes matter more than the single mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/pushpop.s`
Purpose: base H8 push/pop coverage. Symbols/config: `pop r0`, `push r0`. Dependencies/integration: confirms stack transfer mnemonics in the narrow ISA. Risks/study: size-qualified variants are in H/S files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/pushpoph.s`
Purpose: H8/300H push/pop coverage with word and long sizes. Symbols/config: `.h8300h`; `pop.w`, `pop.l`, `push.w`, `push.l`. Dependencies/integration: tests size suffix parsing and long-register support. Risks/study: minimal but architecture-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/pushpops.s`
Purpose: H8/300S push/pop coverage. Symbols/config: `.h8300s`; same forms as H mode. Dependencies/integration: parity test. Risks/study: none beyond mode gating.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/rotsh.s`
Purpose: base H8 rotate/shift coverage on byte registers. Symbols/config: `rotl`, `rotr`, `rotxl`, `rotxr`, `shal`, `shar`, `shll`, `shlr` on `r0l`. Dependencies/integration: confirms unary shift/rotate mnemonic support. Risks/study: count-qualified and wider forms appear only in variant files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/rotshh.s`
Purpose: H8/300H rotate/shift coverage across byte/word/long widths. Symbols/config: `.h8300h`; width-qualified forms for all rotate/shift mnemonics. Dependencies/integration: tests size suffix handling and long-register availability. Risks/study: no immediate shift counts here.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/rotshs.s`
Purpose: H8/300S rotate/shift coverage adding immediate count `#2` variants. Symbols/config: `.h8300s`; byte/word/long forms for each mnemonic with and without count operands. Dependencies/integration: validates count-operand parsing plus width variants. Risks/study: this is the richest shift/rotate coverage among the three files.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/symaddgen.s`
Purpose: small H8/HN function likely targeting symbol/address generation behavior in ordinary code. Symbols/config: `.h8300hn`; label `foo`, stack save/restore of `er6`, stores to `@-4064:16` and to common symbol `_var2`, plus `.comm _var2,2,2`. Dependencies/integration: exercises immediate loads, large negative displacement, symbol-based absolute store, and common symbol relocation. Risks/study: unlike most files, this resembles compiler output.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t01_mov.s`
Purpose: massive H8SX golden-encoding regression for `mov*`, `ldm/stm`, `eepmov`, `movmd`, and related transfer instructions. Symbols/config: `.h8300sx`; every instruction line carries expected opcode bytes in comments, and covers immediate, register, indirect, indexed, absolute, pre/post inc/dec, and memory-to-memory forms. Dependencies/integration: critical binary-tooling file for exact encoding selection, not just syntax acceptance. Risks/study: the hex comments are the oracle; any assembler change here is likely an encoding regression.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t02_mova.s`
Purpose: H8SX golden-encoding regression for `mova` addressing calculations over many operand/address-size combinations. Symbols/config: `.h8300sx`; tests `.b/.w/.l` source-size tags, `.c/.l` result/address variants, direct/indexed/indirect/absolute address sources, and expected hex comments on every line. Dependencies/integration: validates specialized address-computation encodings and operand grammar. Risks/study: naming is dense; the study path is to map suffix pairs to the commented bytes.

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t03_add.s`
Purpose: H8SX golden-encoding regression for `add.b/.w/.l` across immediate, register, memory, indexed, absolute, and memory-to-memory forms. Symbols/config: `.h8300sx`; exhaustive operand matrix with expected opcode bytes in comments, spanning both source and destination addressing modes. Dependencies/integration: very strong exact-encoding coverage for arithmetic plus addressing-mode interaction. Risks/study: like `t01_mov.s`, treat comment bytes as the truth source; the file is too broad to read sequentially without grouping by operand family.
