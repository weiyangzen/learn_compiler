## `sources/llvm-project/llvm/test/MC/Mips/mips-expansions.s`
- Purpose/coverage: exhaustive MC assembler macro-expansion test for MIPS32r2 across little/big endian and PIC/non-PIC modes; `RUN` lines vary `-mattr=-xgot/+xgot`, and comments explicitly tie cases to `MipsAsmParser::expandLoadAddressReg`, `expandLoadAddressImm`, and `expandMemInst`.
- Integration/risk/study notes: validates emitted instruction sequences plus relocation/fixup kinds (`HI16`, `LO16`, `GOT`, `GOT_HI16`, `GOT_LO16`) for `la`, symbol loads/stores, branch-immediate rewrites, and unaligned `ulh/ulhu/ulw/ush/usw` pseudos; notable risk is brittleness from huge endian-sensitive encodings and documented known inefficiencies (`FIXME` identity `move $1,$1` after `loadImmediate`).

## `sources/llvm-project/llvm/test/MC/Mips/mips-fpu-instructions.s`
- Purpose/coverage: positive syntax and encoding test for documented FPU arithmetic, compare, convert, and move/control instructions; runs both `mips32r2` and `mips64r2` with `-show-encoding -show-inst`.
- Integration/risk/study notes: anchors printed syntax, binary encodings, and a few ISA-dependent `MCInst` spellings such as `CVT_D32_W` vs `CVT_D64_W`; it also covers mixed FP/coprocessor move forms (`cfc1/ctc1/mfc0/mtc2/mfhc1/mthc1`, `luxc1/lwxc1/swxc1`), so regressions here usually indicate parser/printer opcode table drift.

## `sources/llvm-project/llvm/test/MC/Mips/mips-hwr-register-names.s`
- Purpose/coverage: verifies `rdhwr` accepts both symbolic hardware register names (`$hwr_cpunum`, `$hwr_synci_step`, `$hwr_ulr`, etc.) and raw numeric forms under `mips32r2`.
- Integration/risk/study notes: checks the printer surrounds `rdhwr` with `.set push/.set mips32r2/.set pop`, reflecting ISA gating in emitted assembly; study note is the visible FIXME that this still depends on printer behavior rather than codegen-produced `.set` directives.

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-delay-slots.s`
- Purpose/coverage: reorder-mode behavioral test that every branch/jump form automatically gets a delay-slot `nop`; covers classic branches, branch-likely forms, FP branches with and without explicit `fcc`, and jump aliases.
- Integration/risk/study notes: important for assembler scheduling semantics rather than raw encodings; alias lowering is part of the contract (`j $7 -> jr`, `jal $25 -> jalr`), so failures point at instruction-expansion or implicit-nop insertion logic.

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-instructions.s`
- Purpose/coverage: positive encoding test for branch and jump syntax under both `mips32r2` and `mips64r2`, with `.set noreorder` so delay-slot `nop`s are explicit input rather than assembler-inserted output.
- Integration/risk/study notes: checks alias normalization (`j $7`, `jal $25`, `jal $4,$25`) and relocation-based `jalx lab` via `fixup_Mips_26`; this file complements `mips-jump-delay-slots.s` by separating encoding correctness from delay-slot insertion policy.

## `sources/llvm-project/llvm/test/MC/Mips/mips-jump-pc-region.s`
- Purpose/coverage: object/disassembly regression for `j`, `jal`, and `jalx` target encoding when code is forced into the second 256 MB region via `.org 256*1024*1024 + 12`.
- Integration/risk/study notes: depends on `llvm-mc` object emission and `llvm-objdump` decoding; the key study point is PC-region-relative jump encoding, where the upper region bits come from the branch PC and are easy to mishandle.

## `sources/llvm-project/llvm/test/MC/Mips/mips-memory-instructions.s`
- Purpose/coverage: compact positive syntax/encoding test for basic memory loads/stores on `mipsel` MIPS32r2, including omitted-zero-offset forms like `sw $7, ($5)` and `lw $7, ($7)`.
- Integration/risk/study notes: anchors parser acceptance and printer normalization for GPR/FPR memory ops (`sb/sc/sh/sw/swc1/swl`, `lb/lw/lbu/lh/lhu/ll`); because only simple in-range offsets are used, this file is a baseline companion to the macro-expansion stress tests.

## `sources/llvm-project/llvm/test/MC/Mips/mips-noat.s`
- Purpose/coverage: negative test that pseudo-instructions needing `$at` fail under `.set noat` or `.set at=$0`, while the same expansion succeeds when assembler temporary use is enabled.
- Integration/risk/study notes: uses `not llvm-mc` plus stdout/stderr checks, so it validates both expansion behavior and exact diagnostic text; this guards a common assembler-state bug where macro expansion ignores `.set` availability of `$1`.

## `sources/llvm-project/llvm/test/MC/Mips/mips-pc16-fixup.s`
- Purpose/coverage: boundary test for branch PC16 fixup range using `b foo` plus `.space 131072 - 8` to account for the branch and its automatically inserted delay-slot `nop`.
- Integration/risk/study notes: the single assertion is absence of “out of range PC16 fixup”; it is tightly coupled to instruction sizing and delay-slot insertion, so off-by-one regressions in either path will surface here.

## `sources/llvm-project/llvm/test/MC/Mips/mips-pdr-bad.s`
- Purpose/coverage: parser/diagnostic negative suite for MIPS procedure-descriptor directives: `.ent`, `.frame`, `.mask`, `.fmask`, and `.end`.
- Integration/risk/study notes: exercises missing operands, non-absolute expressions, extra tokens, and mismatched `.ent/.end` nesting; visible risk is that two comments use `AMS:` instead of `ASM:`, so those expected diagnostics are not actually checked by the declared `FileCheck` prefix.

## `sources/llvm-project/llvm/test/MC/Mips/mips-pdr.s`
- Purpose/coverage: positive end-to-end test for `.ent/.frame/.mask/.fmask/.end` emission, both as pretty-printed assembly and as object-file `.pdr` contents plus relocations.
- Integration/risk/study notes: validates `.pdr` section size/data layout and `.rel.pdr` relocations against `.text` and `_global_foo`; this is ABI-relevant metadata coverage, not just parser coverage, and failures can break debugger/unwinder consumers.

## `sources/llvm-project/llvm/test/MC/Mips/mips-rdata.s`
- Purpose/coverage: object-section test that `.rdata` input is normalized to ELF `.rodata` with `SHT_PROGBITS` and only `SHF_ALLOC`.
- Integration/risk/study notes: depends on `llvm-readobj -S`; small but ABI-significant, since wrong section naming/flags affects linker treatment and constant-data placement.

## `sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp32.s`
- Purpose/coverage: verifies `.reginfo` contents for ELF32 MIPS when FP register usage comes from FP32-style instruction operands; comments annotate which FPRs are read/written.
- Integration/risk/study notes: integration is object metadata generation rather than textual assembly; the packed hex payload implicitly encodes used GPRs and FP mask state, so this is a regression test for backend register-usage accounting.

## `sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp64.s`
- Purpose/coverage: analogous register-usage metadata test for `+msa,+fp64`, split across ELF32 (`.reginfo`) and ELF64 (`.MIPS.options`) ABIs, with both MIPS32 and MIPS64 triples.
- Integration/risk/study notes: comments highlight the changed FP64 read/write semantics and added MSA register use via `add_a.b $w26/$w27`; this is important ABI/binary-tooling coverage because section format changes with ABI even when source instructions are similar.

## `sources/llvm-project/llvm/test/MC/Mips/mips-register-names-invalid.s`
- Purpose/coverage: regression test for invalid register-number diagnostics, specifically `$32` which previously triggered an assertion instead of a normal error.
- Integration/risk/study notes: minimal parser-hardening test covering both standalone register operands and memory-base operands; useful study note is that it targets an off-by-one bug in numeric register validation.

## `sources/llvm-project/llvm/test/MC/Mips/mips-register-names-o32.s`
- Purpose/coverage: positive alias-mapping test for o32 GPR names by checking the encoded register number in `addiu`; includes uppercase `$AT` and the `$fp`/`$s8` alias.
- Integration/risk/study notes: this is effectively a register-name lookup table test for the assembler/parser; because every line isolates one alias, it is a good quick reference for ABI-specific naming conventions.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2-wrong-error.s`
- Purpose/coverage: regression test on MIPS1 that several MIPS2-only memory instructions (`ldc2/ldc3/ll/sc/sdc2/sdc3`) are rejected with feature-gating diagnostics rather than misleading operand errors.
- Integration/risk/study notes: uses `not llvm-mc` and checks stderr only; its role is diagnostic quality control for ISA gating in the parser/matcher.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2.s`
- Purpose/coverage: broad MIPS1 negative suite for MIPS2-era instructions, including branch-likely variants, trap instructions, FP rounding/convert extensions, `sync`, and long-format FP conversions.
- Integration/risk/study notes: the important symbol/configuration is `-mcpu=mips1` with `.set noat`; this file is a coverage net for matcher feature bits, so unexpected assembly success usually means an ISA predicate regressed.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3-wrong-error.s`
- Purpose/coverage: MIPS1 regression test for MIPS3-only memory/atomic instructions (`ldl/ldr/scd/sdl/sdr` plus related loads/stores) that used to produce wrong diagnostics.
- Integration/risk/study notes: narrowly focused on error quality, not completeness; good companion to the fuller `invalid-mips3.s` feature-gating file.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3.s`
- Purpose/coverage: extensive MIPS3-on-MIPS1 negative suite for 64-bit integer ALU/shift ops, FP long conversions, `dmfc1/dmtc1`, `lld/lwu`, and other MIPS3 additions.
- Integration/risk/study notes: several lines intentionally probe alias/parser variants (`dneg`, immediate-looking forms, shift spellings), so it exercises both opcode gating and operand-form resolution.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32.s`
- Purpose/coverage: MIPS32-specific invalid-on-MIPS1 checks, mainly `sync` subtypes and non-zero selectors on `mfc0/mtc0/mfc2/mtc2`.
- Integration/risk/study notes: study note is that selector validation is ISA-sensitive: on pre-MIPS32 ISAs the selector must be zero rather than merely feature-gated.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32r2.s`
- Purpose/coverage: validates that MIPS32r2-only instructions `di`, `ei`, `ext`, and `ins` are rejected on `mips1`.
- Integration/risk/study notes: small feature-gating sanity test; useful because these instructions are often added via late ISA predicates and can accidentally leak into older CPUs.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4-wrong-error.s`
- Purpose/coverage: regression test for MIPS4-era features on MIPS1 where the desired failure is “feature not enabled,” not a secondary parse error.
- Integration/risk/study notes: includes non-zero `fcc` branch-likely forms and MIPS3/4-style memory ops; complements the larger `invalid-mips4.s` suite by emphasizing diagnostic class.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4.s`
- Purpose/coverage: comprehensive MIPS4-on-MIPS1 negative suite covering non-zero `fcc` use, 64-bit ops, indexed FP memory, conditional moves, `eret`, and many FP convert/round variants.
- Integration/risk/study notes: this file is especially valuable for feature-cross-product coverage because MIPS4 mixes new FP condition-code namespace with new integer/CP instructions; failures can indicate either ISA gating or register-class rule bugs.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5-wrong-error.s`
- Purpose/coverage: regression suite for paired-single (`*.ps`) instructions on MIPS1 that currently fail as `unknown instruction`, plus checks that non-zero `fcc` compare forms report the ISA-level `fcc` error.
- Integration/risk/study notes: it documents present diagnostic limitations rather than ideal behavior; useful as a map of unsupported paired-single mnemonic surface area.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5.s`
- Purpose/coverage: full MIPS5-on-MIPS1 negative suite, covering paired-single arithmetic/conversions, later FP indexed memory ops, conditional moves, and `ldc1/sdc1`.
- Integration/risk/study notes: integration role is broad matcher-feature regression coverage; because paired-single syntax is dense and overlaps ordinary FP naming, this file is a good study reference for what MIPS1 must reject.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/sd.s`
- Purpose/coverage: object/disassembly test that the MIPS1 `s.d` alias is accepted and lowered into two `swc1` stores, with endian-dependent order.
- Integration/risk/study notes: depends on `llvm-objdump` output, not assembler text alone; useful ABI note is that doubleword FP store aliasing on older ISAs is implemented as paired singleword stores.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/valid-xfail.s`
- Purpose/coverage: XFAIL harness for instructions that should be valid eventually (`lwc0`/`swc0` with named coprocessor-0 registers) but still fail; the test is inverted so any encoding causes XPASS.
- Integration/risk/study notes: this is intentional debt tracking rather than stable correctness coverage; it marks missing parser support without blocking the suite.

## `sources/llvm-project/llvm/test/MC/Mips/mips1/valid.s`
- Purpose/coverage: very broad positive MIPS1 syntax/alias test with `-show-encoding -show-inst`; covers integer/FP ops, aliases/pseudos, relocations, branch/jump fixups, coprocessor moves, and special instruction spellings.
- Integration/risk/study notes: especially important symbols/configuration are `.set noat`, later `.set at`, local label `1:`, and the trailing `%hi/%lo(g_8)` relocation cases; study note is that it documents many canonical rewrites (`move`, `neg`, `not`, `sgt`, shift aliases) and also validates the assembler-emitted rounding-mode sequence for `trunc.w.{s,d}`.

## `sources/llvm-project/llvm/test/MC/Mips/mips16/invalid.s`
- Purpose/coverage: negative MIPS16 smoke test ensuring `nop` accepts no extra operand forms.
- Integration/risk/study notes: tiny but useful parser guard for MIPS16 mode; all three failures are operand-shape errors rather than feature-gating issues.

## `sources/llvm-project/llvm/test/MC/Mips/mips16/valid.s`
- Purpose/coverage: minimal positive MIPS16 test that a bare `nop` assembles with `-mattr=+mips16`.
- Integration/risk/study notes: integration role is smoke coverage for enabling the MIPS16 parser/encoder path; absence of checks means it mainly guards against outright assembler failure.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3-wrong-error.s`
- Purpose/coverage: MIPS2 regression test for MIPS3-only instructions where earlier failures produced the wrong message; mixes feature-gated ops (`ldl/ldr/scd/sdl`) with intentionally invalid register aliases (`$a5`, `$a7`) that should still diagnose as operand errors.
- Integration/risk/study notes: this file is as much about parse-stage precedence as ISA gating: invalid-register diagnostics should win when the token itself is bad.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3.s`
- Purpose/coverage: broad MIPS3-on-MIPS2 negative coverage for 64-bit ALU/shifts, long FP conversions, `eret`, `lld/lwu`, and related additions.
- Integration/risk/study notes: compared with the MIPS1 version, it removes MIPS2-valid instructions from the reject set; useful for studying incremental ISA layering across MIPS generations.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32.s`
- Purpose/coverage: MIPS32-on-MIPS2 negative suite covering `clo/clz`, `deret/eret`, `jr.hb/jalr.hb`, multiply-add family, conditional moves, `mul`, selector rules, `sync` subtype, and non-zero `fcc` diagnostics.
- Integration/risk/study notes: strong integration test for the boundary between pre-MIPS32 and MIPS32 semantics; several lines verify that the assembler emits specialized diagnostics (`selector must be zero`, `s-type must be zero`) rather than only generic feature errors.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2-xfail.s`
- Purpose/coverage: known-failing negative test that `rdhwr $sp,$11` should be rejected on MIPS2 but currently is not; XFAIL keeps the issue visible.
- Integration/risk/study notes: this is explicit technical-debt tracking for ISA gating of `rdhwr`; the inverted `not FileCheck` pattern means it XPASSes when the assembler finally starts rejecting it.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2.s`
- Purpose/coverage: large MIPS32r2-on-MIPS2 reject suite covering `di/ei`, `ext/ins`, `rotr*`, `seb/seh/wsbh`, `pause`, FP indexed loads/stores, high-half FP moves, fused multiply-add/subtract variants, and many conditional-move forms.
- Integration/risk/study notes: important because it tests both ISA predicates and condition-code namespace restrictions together; this is one of the denser matcher-regression files in the subset.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4-wrong-error.s`
- Purpose/coverage: targeted regression test for MIPS4-only instructions on MIPS2 that historically reported the wrong error class.
- Integration/risk/study notes: keeps non-zero `fcc` and `scd/sdl/sdr` failures honest; small but useful for preserving diagnostic specificity during matcher refactors.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4.s`
- Purpose/coverage: full MIPS4-on-MIPS2 negative suite spanning 64-bit ops, FP long conversions, conditional moves, indexed FP memory, `eret`, and non-zero `fcc` condition codes.
- Integration/risk/study notes: functionally similar to the MIPS1 MIPS4 file but calibrated for MIPS2’s larger valid baseline; good study note is how many errors are still feature-gating rather than parser-shape failures.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5-wrong-error.s`
- Purpose/coverage: regression file documenting that paired-single MIPS5 mnemonics on MIPS2 currently fail as `unknown instruction`.
- Integration/risk/study notes: unlike the fuller invalid suites, this one exists to lock in present diagnostic behavior for unsupported `*.ps` mnemonics until the assembler learns to classify them more precisely.
