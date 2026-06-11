## `sources/llvm-project/llvm/test/MC/Mips/mips64-instalias-imm-expanding.s`
Purpose: exhaustive MC alias-expansion test for MIPS64 immediates across `add/addi`, `addu/addiu`, bitwise ops, `nor`, `slt/slti`, and `sltu/sltiu`.
Important symbols/configuration: `llvm-mc -triple mips64el-unknown-linux -show-encoding -print-imm-hex`; `FileCheck` asserts exact expansion sequences and encodings. Patterns cover 16-bit, 32-bit, and 64-bit immediates, sign extension, and expression folding like `~(...)`.
Dependencies/integration: exercises assembler constant materialization (`lui`, `ori`, `addiu`, `dsll`, `dsrl32`) and pseudo lowering rules, including temporary register use (`$1`/`$at`) versus destination-register materialization in 3-operand forms.
Risks: very brittle by design; output formatting/alignment changes or alias strategy changes will break it. Several `FIXME` comments document knowingly inefficient expansions for large 64-bit immediates.
Study notes: good map of current lowering heuristics: small signed immediates prefer `addi/addiu/slti/sltiu`; zero-extended 16-bit masks use `andi/ori/xori`; larger constants are synthesized piecewise.

## `sources/llvm-project/llvm/test/MC/Mips/mips64-instructions.s`
Purpose: minimal smoke test for two indexed FP load/store instructions.
Important symbols/configuration: `llvm-mc ... -mcpu=mips64r2`; checks `ldxc1` and `sdxc1` exact encodings.
Dependencies/integration: validates instruction-table coverage for FP indexed memory ops and register-name aliases (`$a0`, `$t9`).
Risks: narrow coverage; only one encoding each, no negative cases.
Study notes: useful as the simplest “is this opcode wired up at all?” test.

## `sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-n32-n64.s`
Purpose: verifies GPR name-to-number mapping for n32/n64 ABIs, including compatibility aliases and warnings.
Important symbols/configuration: runs `llvm-mc` twice, default and `-target-abi n32`; `.set noat`; `daddiu` encoding second byte identifies source register number. `WARNING` checks validate diagnostics for `$t4-$t7`.
Dependencies/integration: touches ABI-specific register-name tables and diagnostic suggestions (`Did you mean $t0?` etc.).
Risks: line-number-based warning checks are fragile if lines move; assumes current warning wording.
Study notes: key nuance is that `t0-t3` map to registers 12-15 in n32/n64, while `t4-t7` are accepted only with warnings as O32-only names.

## `sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-o32.s`
Purpose: verifies O32 register-name mapping on a MIPS64 target.
Important symbols/configuration: `llvm-mc ... -target-abi o32`; `.set noat`; uses `addiu` to make register numbers visible in encodings.
Dependencies/integration: validates ABI-dependent register alias tables, especially classic O32 `t0-t7`, `k0/k1`, `fp/s8`.
Risks: only positive coverage; no warning/error behavior.
Study notes: contrasts directly with the n32/n64 file: here `t0-t7` occupy 8-15 conventionally.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/abiflags.s`
Purpose: checks `.MIPS.abiflags` emission for `mips64` + `n64`.
Important symbols/configuration: `.module fp=64`; assembly output must echo that, object output must contain section type `SHT_MIPS_ABIFLAGS` with exact 24-byte payload `00004001...`.
Dependencies/integration: covers assembler-to-object metadata emission and `llvm-readobj` decoding.
Risks: raw section bytes make the test tightly coupled to ABI-flags layout.
Study notes: the first word differs across ISA-revision variants in sibling tests; here it encodes the base `mips64` revision.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips32r2.s`
Purpose: negative test ensuring `di/ei` are rejected when only `mips64` CPU features are enabled on a 32-bit triple.
Important symbols/configuration: `not llvm-mc ... -triple=mips-unknown-linux -mcpu=mips64`; checks uniform “instruction requires a CPU feature not currently enabled”.
Dependencies/integration: validates feature gating independent of operand form (`di $s8` and bare `di`).
Risks: only checks message class, not feature name specificity.
Study notes: this is about ISA revision gating, not syntax.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2-xfail.s`
Purpose: tracks a known bug where `rdhwr` should be rejected for `-mcpu=mips4` on a MIPS64 triple but currently is not.
Important symbols/configuration: `XFAIL: *`; `not llvm-mc` plus `not FileCheck`, with `CHECK-NOT: error`.
Dependencies/integration: sentinel for future behavior change in feature gating.
Risks: intentionally inverted logic is easy to misread; once fixed it will XPASS and require cleanup.
Study notes: treat this as debt documentation, not specification.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2.s`
Purpose: large negative suite for instructions added after base `mips64`, plus operand-range validation for `dins*`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64`; checks both feature-gating errors (`dext*`, `drotr*`, `seb`, `wsbh`, `pause`, `mfhc1`, `mthc1`, `di/ei`) and “invalid operand for instruction” for bad `dins/dinsm/dinsu` immediates.
Dependencies/integration: exercises decoder feature bits and semantic operand validators.
Risks: mixed concerns in one file can obscure regressions: a parser change could satisfy one class and still miss another.
Study notes: the `dins*` range cases show assembler-side semantic checks even when the instruction itself is unavailable for the selected CPU.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/valid-xfail.s`
Purpose: catalog of instructions that ought to assemble for `mips64` but currently do not.
Important symbols/configuration: `XFAIL: *`; `CHECK-NOT: encoding`; includes paired-single FP, MDMX/vector-ish ops, and some CP0 forms.
Dependencies/integration: serves as implementation backlog for MC layer coverage.
Risks: stale XFAIL lists can hide real progress or regressions if not maintained.
Study notes: many missing items overlap later `r2/r3/r5` XFAIL files, showing long-standing gaps rather than revision-specific issues.

## `sources/llvm-project/llvm/test/MC/Mips/mips64/valid.s`
Purpose: broad positive conformance suite for base MIPS64 assembly, aliasing, fixups, instruction printing, and encodings.
Important symbols/configuration: `llvm-mc ... -show-encoding -show-inst -mcpu=mips64`; covers integer, FP, branch, trap, load/store, CP0/CP1, aliases (`move`, `not`, `neg`, `dsubi`), relocation operands `%hi/%lo`, and `MCInst` printer names.
Dependencies/integration: central end-to-end test of parser, alias lowering, encoder, fixups, instruction printer, and ABI-sensitive relocation syntax.
Risks: huge surface area means failures can be hard to localize; some checks depend on printer exact spelling and temporary label names.
Study notes: especially useful for understanding canonicalization rules: many pseudos are expected to print as real instructions (`add` -> `addi`, `l.s` -> `lwc1`, `s.s` -> `swc1`).

## `sources/llvm-project/llvm/test/MC/Mips/mips64eb-fixups.s`
Purpose: validates big-endian object encoding of local-label difference expressions emitted via `.2byte/.4byte/.8byte`.
Important symbols/configuration: section `.fixups`; symbolic diffs `$diff0..2` from `$loc0`; checked with `llvm-readobj -S --sd`; expected `AddressSize: 64bit`.
Dependencies/integration: covers assembler expression evaluation, endianness, width truncation/extension, and section-data emission.
Risks: byte-level checks are exact and endian-specific.
Study notes: the emitted data shows 1-, 2-, and 3-byte distances serialized into 16/32/64-bit fields in big-endian order.

## `sources/llvm-project/llvm/test/MC/Mips/mips64extins.s`
Purpose: validates `dext/dextu/dextm` and `dins/dinsu/dinsm` encoding/disassembly behavior, including alias normalization.
Important symbols/configuration: object path uses `llvm-objdump -d`; asm path checks printer canonicalization. Edge values test when generic `dext/dins` should print as specialized `*m/*u` forms.
Dependencies/integration: exercises instruction aliases in both directions: parse aliases, encode canonical opcode, disassemble back to normalized spelling.
Risks: dual-tool dependence means failures may come from assembler or disassembler.
Study notes: good reference for the boundary between base and specialized extract/insert mnemonics: position/size determine canonical printed form.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/abi-bad.s`
Purpose: negative ABI/directive test for `.set fp=xx`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r2 -target-abi n64`; exact error says directive requires O32 ABI.
Dependencies/integration: validates assembler directive semantic checks, not opcode handling.
Risks: tied to exact diagnostic text/caret placement.
Study notes: this same pattern repeats for `r3` and `r5`, showing directive policy is ISA-independent.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/abiflags.s`
Purpose: checks `.MIPS.abiflags` emission for `mips64r2`.
Important symbols/configuration: same structure as base test, but section data begins `00004002`, encoding ISA revision 2.
Dependencies/integration: object metadata generation for ISA revision upgrades.
Risks: exact byte checks must change if ABI-flags schema or default flags change.
Study notes: compare only the revision nibble/word against sibling `abiflags.s` tests.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/invalid.s`
Purpose: assembler semantic-negative suite for `mips64r2`.
Important symbols/configuration: rejects bad unsigned immediates (`andi/ori/xori`, `cache/pref`), bad shift ranges, `jalr.hb` src/dst equality, and extensive `dext/dins` family positional/size constraints with specific messages like `size plus position are not in the range 33 .. 64`.
Dependencies/integration: targets operand validators and instruction-specific semantic rules added in r2.
Risks: many line/column-sensitive checks; changing validator wording will require bulk updates.
Study notes: this file documents the most detailed immediate-range contract in the subset.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid-xfail.s`
Purpose: backlog of unimplemented-but-should-be-valid `mips64r2` instructions.
Important symbols/configuration: `XFAIL: *`; includes paired-single FP, EVA-style loads/stores, guest/TLB ops, CP0 extras, DSP-ish ops.
Dependencies/integration: implementation gap tracker for r2 feature set.
Risks: same as other XFAIL files; easy for it to rot.
Study notes: relative to base `mips64` XFAIL, this adds r2-specific system and EVA instructions.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid.s`
Purpose: large positive suite for MIPS64r2, extending base MIPS64 with new r2 instructions and updated legality.
Important symbols/configuration: adds checks for paired-single ops (`add.ps`, `mul.ps`, `pll/plu/pul/puu.ps`), bitfield ops (`dext*`, `dins*`), rotate ops (`drotr*`, `rotr*`), byte/halfword swap/sign-extend (`dsbh/dshd/seb/seh/wsbh`), `di/ei`, `pause`, `jr.hb/jalr.hb`, `synci`, `mfhc1/mthc1`, `rdhwr`.
Dependencies/integration: verifies feature-enabled parsing/encoding, printer `.set push/.set mips32r2/.set pop` around `rdhwr`, and reuse of all base alias/fixup machinery.
Risks: some checks depend on printer implementation details rather than just encoding.
Study notes: best file here for understanding what r2 adds over baseline.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/abi-bad.s`
Purpose: same `.set fp=xx` rejection test for `mips64r3`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r3 -target-abi n64`; exact O32-only error.
Dependencies/integration: directive semantics stay enforced across ISA revisions.
Risks: diagnostic text coupling.
Study notes: no r3-specific behavior beyond ensuring consistency.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/abiflags.s`
Purpose: `.MIPS.abiflags` emission test for `mips64r3`.
Important symbols/configuration: same section assertions, with data beginning `00004003`.
Dependencies/integration: ISA revision propagation into object ABI metadata.
Risks: raw-byte brittleness.
Study notes: this file is effectively a revision bump checkpoint.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/invalid.s`
Purpose: semantic-negative tests for r3 assembler constraints.
Important symbols/configuration: rejects out-of-range `cache/pref`, `drotr32`, invalid `jalr.hb` source/destination equality, and invalid register number `$32` in `sd`.
Dependencies/integration: operand validation for instructions still present in r3.
Risks: coverage is thin compared with r2/r5; only a few representative errors.
Study notes: the `$32` case confirms register parsing/validation remains explicit in MC.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid-xfail.s`
Purpose: known-missing valid r3 instructions.
Important symbols/configuration: identical structure to r2 XFAIL, with additional MDMX-style `alnv.ob` entries.
Dependencies/integration: backlog tracker for higher-revision implementation gaps.
Risks: duplicated XFAIL lists across revisions can drift independently.
Study notes: suggests little new assembler support landed specifically for r3 in this area.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid.s`
Purpose: positive suite for r3; mostly same breadth as r2 with r3-legal instruction set.
Important symbols/configuration: retains r2 additions, base alias/fixup checks, and printer checks; no obvious major r3-only opcode additions in visible content.
Dependencies/integration: regression guard that r3 does not lose r2 functionality.
Risks: duplication with r2 means maintenance burden; divergence can be accidental.
Study notes: this file reads more like “r3 inherits r2 behavior” than a distinct feature test.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/abi-bad.s`
Purpose: same O32-only directive rejection for `.set fp=xx` on `mips64r5`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r5 -target-abi n64`.
Dependencies/integration: directive validator consistency.
Risks: exact message coupling.
Study notes: purely policy coverage.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/abiflags.s`
Purpose: `.MIPS.abiflags` emission for `mips64r5`.
Important symbols/configuration: object bytes begin `00004005`.
Dependencies/integration: ensures ISA revision 5 is encoded in ABI flags.
Risks: byte-level fragility.
Study notes: follows the same metadata template as earlier revisions.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64.s`
Purpose: feature-gating check that `eretnc` is rejected on base `mips64`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64`; checks standard “CPU feature not currently enabled”.
Dependencies/integration: revision gating for an r5 system instruction.
Risks: minimal coverage, single opcode.
Study notes: paired with similar tests for `mips64r2` and `mips64r3`.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r2.s`
Purpose: same `eretnc` negative test, but against `mips64r2`.
Important symbols/configuration: `-mcpu=mips64r2`.
Dependencies/integration: confirms feature remains unavailable before r5.
Risks: single-case only.
Study notes: isolates ISA revision boundary cleanly.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r3.s`
Purpose: same `eretnc` rejection for `mips64r3`.
Important symbols/configuration: `-mcpu=mips64r3`.
Dependencies/integration: feature gating continuity.
Risks: same as the other `eretnc` tests.
Study notes: these three files collectively specify minimum revision for `eretnc`.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid.s`
Purpose: broad r5 semantic-negative suite covering immediates, registers, CP0 select fields, and memory operand validation.
Important symbols/configuration: rejects invalid `cache/pref`, `drotr32`, `jalr.hb`, `dmtc0/dmfc0` select values outside 3 bits, invalid GPR/FPR/CPR numbers (`$32`, `$f32`), and memory offsets outside signed 16-bit range for `ldc1/sdc1/lwc1/swc1/ldc2/sdc2/lwc2/swc2`.
Dependencies/integration: stresses parser/register validation and memory operand constraints across coprocessor load/store families.
Risks: dense and repetitive; easy to miss if one instruction family changes message wording.
Study notes: best single file here for operand-validation behavior on loads/stores and CP0 select operands.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/valid-xfail.s`
Purpose: XFAIL inventory for still-missing valid r5 instructions.
Important symbols/configuration: same pattern and largely same instruction list as r3 XFAIL.
Dependencies/integration: backlog tracker for unimplemented advanced FP/DSP/system ops.
Risks: duplicated maintenance.
Study notes: visible content suggests r5 did not close many long-standing gaps.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/valid.s`
Purpose: positive suite for r5, extending earlier revisions with `eretnc` and EVA/extended-offset acceptance.
Important symbols/configuration: new checked opcode is `eretnc`; several loads in visible body use very large negative offsets like `-2147483649`, indicating assembler acceptance paths beyond plain 16-bit signed immediates for some mnemonics in r5.
Dependencies/integration: reuses all prior r2/r3 coverage plus r5-specific feature enablement.
Risks: the huge-offset cases are subtle and could reflect aliasing or alternative addressing semantics; without adjacent implementation files, interpretation should stay limited to “accepted by assembler”.
Study notes: compare directly against r3 valid file to spot the true r5 delta: `eretnc` and expanded accepted operand forms.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1-wrong-error.s`
Purpose: regression test for r6 rejection of obsolete/cop2 and unaligned-word instructions, with attention to current error class.
Important symbols/configuration: `bc2f/bc2t` expect `unknown instruction`; `lwl/lwr/swl/swr` and `lwc3/swc3` expect feature-gating errors; pseudo-EVA spellings `lwle/lwre/swle/swre` expect `invalid operand for instruction`.
Dependencies/integration: documents current diagnostic behavior, even when arguably “wrong” per filename.
Risks: filename explicitly says diagnostics are wrong; this is guarding current output, not ideal output.
Study notes: useful for distinguishing parser rejection from feature rejection in r6.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1.s`
Purpose: verifies many legacy MIPS I / pre-r6 encodings and aliases are rejected under `mips64r6`.
Important symbols/configuration: rejects immediate-form aliases like `add ... imm`, branch-likely/trap-style legacy ops, old compare forms (`c.ngl.d`, `c.sf.s`), HI/LO move/mult instructions, and pseudo `sub` immediate aliases.
Dependencies/integration: r6 ISA-pruning regression coverage.
Risks: comments note some instructions (`div/divu`) were re-encoded elsewhere, so this file is intentionally partial.
Study notes: good source for “removed in r6” examples, especially branch-likely and HI/LO-dependent forms.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips2.s`
Purpose: extends r6 removal checks to MIPS II-era instructions and branch-likely/trap-immediate forms.
Important symbols/configuration: rejects `bc1fl/bc1tl`, `beql/bnel`, `bgezall/bgezl/bgtzl/blezl/bltzall/bltzl`, HI/LO moves/mults, and trap immediates `teqi/tgei/tgeiu/tlti/tltiu/tnei`.
Dependencies/integration: confirms r6 assembler feature tables no longer admit these mnemonics.
Risks: similar to prior file, only checks generic feature-gating error.
Study notes: together with the MIPS1 invalid file, this defines much of the r6 deprecation surface.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3-wrong-error.s`
Purpose: regression test for r6 handling of removed MIPS III unaligned doubleword/word load-store families and their pseudo names.
Important symbols/configuration: `ldl/ldr/sdl/sdr/lwl/lwr/swl/swr` expect feature-gating errors; `ldle/ldre/sdle/sdre` expect `unknown instruction`; `lwle/lwre/swle/swre` expect invalid-operand errors.
Dependencies/integration: exercises exact diagnostic routing for removed memory instructions in r6.
Risks: as in the other `wrong-error` file, this codifies current imperfect diagnostics.
Study notes: separates “recognized but unavailable” from “not recognized at all” cases within closely related mnemonic families.
