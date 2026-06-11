## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3.s`
- Purpose/coverage: negative `llvm-mc` test for `-mcpu=mips64r6` on a `mips64` triple, asserting older MIPS III-era instructions like `addi`, `bgezal`/`bltzal`, `mult*`, `dmult*`, `mfhi`/`mflo`, `mthi`/`mtlo`, and trap-immediate forms are rejected with “instruction requires a CPU feature not currently enabled”.
- Notes: Uses stderr `FileCheck` with line anchors, so wording/line shifts are fragile. The comments explicitly document that `ddiv*`/`div*` moved to `valid.s`, which is useful when tracing ISA re-encodings rather than simple removals.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips32-wrong-error.s`
- Purpose/coverage: regression test for MIPS32r6 mode on a 32-bit triple where COP2 branch forms (`bc2f`, `bc2fl`, `bc2t`, `bc2tl`) are rejected, but currently with the wrong diagnostic: `unknown instruction`.
- Notes: This is intentionally documenting a known diagnostic-quality bug, not desired final behavior. Integration-wise it prevents accidental diagnostic churn while the parser/feature predicate issue remains unresolved.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4-wrong-error.s`
- Purpose/coverage: minimal wrong-error test for `bc2tl` and `bc2fl` under `-mcpu=mips32r6`, again asserting rejection currently appears as `unknown instruction`.
- Notes: Smaller than the MIPS32 wrong-error file and focused on the MIPS IV subset. Risk is that a future fix to feature diagnostics will require coordinated updates across both wrong-error tests.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4.s`
- Purpose/coverage: negative MIPS64r6 test for instructions carried from MIPS IV such as `bc1fl`, `bc1tl`, `ldxc1`/`lwxc1`/`sdxc1`/`swxc1`, `prefx`, plus `bgezal`/`bltzal`, all expected to fail with feature-gating errors.
- Notes: Uses `llvm-mc` plus stderr `FileCheck`; this file sits in the ISA-pruning coverage for r6 assembler behavior. Study point: indexed FP memory ops and branch-likely forms are treated as unavailable features, not syntax errors.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5-wrong-error.s`
- Purpose/coverage: documents current wrong diagnostics for paired-single/MIPS V instructions (`abs.ps`, `alnv.ps`, `bc1any*`, many `c.*.ps`, `mov*.ps`, `madd.ps`, `nmadd.ps`, etc.) under `mips64r6`; all are checked as `unknown instruction`.
- Notes: This is a pure diagnostic-baseline file, valuable when working on mnemonic recognition vs feature gating. The large instruction spread shows the issue is broad across paired-single parsing, not a single opcode family.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5.s`
- Purpose/coverage: negative test for MIPS V/r5-era instructions that r6 should reject with feature errors, including paired-single arithmetic/conversions (`add.ps`, `sub.ps`, `mul.ps`, `cvt.ps.pw`, `cvt.pw.ps`, `pll/plu/pul/puu.ps`) and indexed FP loads/stores (`luxc1`, `suxc1`).
- Notes: Like other `invalid-mips*.s` files, it uses line-based stderr checking and acts as feature-removal coverage. The coexistence of this file and the paired-single wrong-error file highlights mixed diagnostic paths for the same general ISA family.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips64.s`
- Purpose/coverage: negative MIPS64r6 test for removed/restricted MIPS64 instructions and aliases such as `addi`, `daddi`, `dadd`, `dsub*`, `jalx`, HI/LO moves, conditional moves (`movf/movn/movt/movz` and FP variants), `mult*`, `dmult*`, and trap-immediate forms.
- Notes: This is broader than `invalid-mips3.s`, covering both 64-bit arithmetic aliases and legacy control/HI-LO behavior. Comments again note `ddiv*`/`div*` re-encodings are covered elsewhere, which matters when following semantic continuity across ISA revisions.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid.s`
- Purpose/coverage: large negative operand-validation suite for instructions that exist in MIPS64r6 but should be rejected for bad operands, ranges, register numbers, branch targets, or directive-state interactions. It covers immediate width/range checks (`align`, `aui`, `dext*`, `dins*`, `cache`, `pref`, `lapc`, `lsa`/`dlsa`), register validity, branch operand constraints, and branch range/alignment diagnostics.
- Notes: Uses `local_label`, `.set noreorder`, and `.set noat`, so it also exercises parser state around branches and aliases. Risks are high brittleness from exact column/line expectations and commented-out `FIXME` cases that mark known missing predicate handling.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/relocations.s`
- Purpose/coverage: positive relocation/fixup test for MIPS64r6 PC-relative forms like `lapc`, `beqc`, `bnec`, `beqzc`, `bnezc`, `balc`, `bc`, `aluipc` with `%pcrel_hi`, `addiu` with `%pcrel_lo`, `ldpc`, `lwpc`, `lwupc`, `jialc`, and `jic`.
- Notes: Depends on both `llvm-mc` printer output and object-file relocation inspection via `llvm-readobj -r`. This file is central ABI/binary-tooling coverage because it ties source syntax to exact fixup kinds and ELF relocation records, including `bar-4` addends for branch-style relocations.

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/valid.s`
- Purpose/coverage: the main positive MIPS64r6 encoding/printer/MCInst suite, spanning aliases, branches, PC-relative ops, arithmetic, FP compare/classify/rounding ops, privileged ops, relocations, load/store `%hi/%lo` syntax, and warnings like deprecated `ssnop`.
- Notes: It uses `-show-encoding`, `-show-inst`, stderr warning checks, and symbol/fixup checks, so it is a dense integration test for parser, alias lowering, printer canonicalization, encoder, and warning machinery. Study it first when trying to understand what LLVM considers canonical MIPS64r6 assembly, especially for branch families and macro-like aliases (`move`, `neg`, `sll/srl/sra`, `rdhwr` re-emission via `.set push/pop`).

## `sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx.s`
- Purpose/coverage: checks that `.module fp=xx` is re-emitted in assembly and encoded into `.MIPS.abiflags`, with expected ISA/FP ABI/GPR/CPR sizes varying by command-line CPU/triple combinations.
- Notes: Depends on `llvm-readobj -A` plus section dumping, so it validates both metadata presence and decoded semantic fields. It is ABI-surface coverage rather than instruction coverage, and the `FIXME` notes show GNU attributes are still missing from this path.

## `sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx_set.s`
- Purpose/coverage: similar to the previous file, but adds `.set fp=64` after `.module fp=xx` and checks assembly re-emission plus final `.MIPS.abiflags` contents.
- Notes: Important symbol/config detail is the coexistence of module-level FP mode and later `.set` state. The object check still expects `FP ABI: Hard float (32-bit CPU, Any FPU)`, so this is specifically guarding effective ABI-flag behavior vs textual state changes.

## `sources/llvm-project/llvm/test/MC/Mips/mips_directives.s`
- Purpose/coverage: directive behavior test covering `.ent`, `.abicalls`, `.frame`, `.mask`, `.fmask`, `.set noreorder/reorder`, `.set nomacro/macro`, `.set at=...`, symbol/register aliases via `.set`, `.gpword`, ISA switches, and DSP/DSPR2 feature toggles.
- Notes: This is a mixed parser/printer/encoder test; it verifies side effects such as delay-slot `nop` insertion under `reorder`, no insertion under `noreorder`, and correct re-emission of `.set` directives. Study note: it demonstrates that `.set` can rename registers/symbols (`STORE_MASK`, `FPU_MASK`, `$tmp7`) and immediately affect later parsing.

## `sources/llvm-project/llvm/test/MC/Mips/mips_directives_bad.s`
- Purpose/coverage: malformed-directive diagnostics for `.abicalls`, `.option`, and `.set`, checking tokenization, missing identifiers, and unknown option warnings.
- Notes: This is pure parser error coverage with `not llvm-mc` and stderr `FileCheck`. It is useful for frontend grammar work because it pins exact “unexpected token” vs “warning” behavior, including caret placement.

## `sources/llvm-project/llvm/test/MC/Mips/mips_gprel16.s`
- Purpose/coverage: regression for bug 14456, ensuring `%gp_rel(symbol)` addends are preserved in emitted `R_MIPS_GPREL16`-using instructions by observing disassembly offsets `0($gp)` and `4($gp)`.
- Notes: Uses `llvm-mc -filetype=obj` and `llvm-objdump -d`, so it validates assembled instruction immediates indirectly rather than relocation dumps. Integration-wise this is a small but important linker-facing correctness test for small-data addressing.

## `sources/llvm-project/llvm/test/MC/Mips/mips_lo16.s`
- Purpose/coverage: regression for PR49821 checking that `R_MIPS_LO16` relocations do not wrap around when the symbol has a large positive addend (`.rodata.str1.1+0x8000`).
- Notes: It compares MIPS32 and MIPS64 relocation printouts from `llvm-objdump -d -r`. Study point: the test couples `%hi/%lo(bar)` source syntax with relocation addend formatting, not just instruction encoding.

## `sources/llvm-project/llvm/test/MC/Mips/module-directive-bad.s`
- Purpose/coverage: exhaustive negative matrix proving `.module` must appear before any code-like or state-mutating directive, across many `.set` variants, ISA switches, ASE toggles, and PIC setup directives.
- Notes: The internal `.llvm_internal_mips_reallow_module_directive` escape hatch is the key configuration symbol here; the file repeatedly uses it to verify the restriction can be reset intentionally. Risk is maintenance cost: any new directive considered “code” may need to be added to this matrix.

## `sources/llvm-project/llvm/test/MC/Mips/module-hardfloat.s`
- Purpose/coverage: checks that a sequence of `.module fp=xx`, `.module oddspreg`, `.module softfloat`, `.module hardfloat` ends with assembly output `.module hardfloat` and hard-float ABI flags.
- Notes: This is module-state precedence coverage. It verifies that later `.module` directives override prior FP mode selections in the emitted ABI metadata.

## `sources/llvm-project/llvm/test/MC/Mips/module-softfloat.s`
- Purpose/coverage: simple `.module softfloat` test asserting emitted assembly shows `.module softfloat` and `.MIPS.abiflags` reports `FP ABI: Soft float` with `CPR1 size: 0`.
- Notes: This is a compact ABI metadata regression. Its value is mostly at the assembler state/ABI flag layer, not instruction encoding.

## `sources/llvm-project/llvm/test/MC/Mips/msa/abiflags.s`
- Purpose/coverage: checks `.MIPS.abiflags` section bytes for MSA-enabled assembly with `.module fp=32` and `.set fp=64`.
- Notes: Unlike the generic ABI-flag tests, this one verifies raw section data bytes, not just decoded fields, making it more ABI-binary specific. It shows that MSA participation affects emitted metadata paths even though the source file itself contains only directives.

## `sources/llvm-project/llvm/test/MC/Mips/msa/invalid-64.s`
- Purpose/coverage: MSA negative test in `mips64r2` mode covering `dlsa`/`lsa` shift-range errors, vector element index bounds for `insve.*` and `sldi.*`, immediate bounds for `sat_*`, `shf.*`, `srari.*`, `srlri.*`, and the requirement that the source element in `insve.*` be `[0]`.
- Notes: This is the 64-bit companion to the larger MSA invalid suite. It mixes generic scalar MIPS instructions with MSA element syntax, which is useful when debugging operand-class overlap.

## `sources/llvm-project/llvm/test/MC/Mips/msa/invalid.s`
- Purpose/coverage: comprehensive negative MSA operand suite for immediate widths, signedness, element indices, memory offset/alignment constraints, `lsa`, and invalid scalar/vector operand classes across many instruction families.
- Notes: It is effectively the parser/validator spec for immediate-rich MSA instructions. The breadth makes it high-value for study, but also fragile because many checks pin exact diagnostic categories like “expected 5-bit signed immediate” vs “invalid operand for instruction”.

## `sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive-bad.s`
- Purpose/coverage: verifies `.set nomsa` disables MSA instruction acceptance and `.set msa` re-enables it, with feature-gating errors on MSA ops when disabled.
- Notes: This is feature-state transition coverage rather than encoding coverage. It is useful for distinguishing command-line `-mattr=+msa` from local assembly-state toggles.

## `sources/llvm-project/llvm/test/MC/Mips/msa/set-msa-directive.s`
- Purpose/coverage: positive counterpart to the previous file, checking `.set msa` is re-emitted and allows several `addvi.*` and `subvi.*` instructions.
- Notes: Simple printer/state propagation test using `llvm-mc | FileCheck`. It confirms that local state, not just CLI feature flags, is preserved in assembly output.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2r.s`
- Purpose/coverage: positive encoding suite for two-register MSA operations like `fill.*`, `nloc.*`, `nlzc.*`, and `pcnt.*`.
- Notes: Pure golden-encoding coverage using `-show-encoding`. This is a good entry point for understanding unary/vector-from-scalar instruction encodings before moving to denser 3-operand forms.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2r_msa64.s`
- Purpose/coverage: one-instruction MSA64-only encoding check for `fill.d`.
- Notes: Tiny but targeted coverage for the 64-bit-only lane width. It exists to keep 64-bit MSA-specific decoder/encoder support from regressing separately from the shared 32-bit suite.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2rf.s`
- Purpose/coverage: positive encoding suite for floating-point/format-conversion style 2-register MSA instructions such as `fclass.*`, `fexupl/exupr`, `ffint_*`, `ffql/ffqr`, `flog2.*`, `frint.*`, `frcp.*`, `frsqrt.*`, `fsqrt.*`, `ftint_*`, and `ftrunc_*`.
- Notes: This file concentrates floating/vector functional units without involving 3-register dataflow. Study note: it shows the naming pattern LLVM uses for scalar-format semantics mapped into vector lanes.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_3r.s`
- Purpose/coverage: very large positive encoding suite for 3-register integer/vector MSA ops, including arithmetic, comparisons, packing/unpacking, shifts, averages, dot products, reductions, and shuffle-like forms.
- Notes: This is a core encoding oracle for MSA ALU behavior. Its size makes it especially useful when auditing opcode-field layouts across element widths because many mnemonic families appear side by side.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_3rf.s`
- Purpose/coverage: large positive encoding suite for 3-register floating/vector MSA instructions, including arithmetic/comparisons (`fadd`, `fsub`, `fceq`, `fcle`, `fcult`, etc.), exponent/fused ops, and Q-format arithmetic (`madd_q`, `mul_q`, `maddr_q`, `msubr_q`).
- Notes: This is the floating-point counterpart to `test_3r.s`. Integration role is encoder coverage for MSA FP opcode space, which is easy to confuse with scalar COP1 encodings.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_bit.s`
- Purpose/coverage: encoding checks for immediate bit-manipulation MSA instructions such as `bclri`, `binsli`, `binsri`, `bnegi`, `bseti`, `sat_*`, `slli`, `srai/srari`, and `srli/srlri`.
- Notes: Pairs naturally with `test_i5.s`/`test_i8.s` because it emphasizes element-width-specific immediate packing. Good study file for understanding how bit-position/immediate ranges scale by lane width.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_cbranch.s`
- Purpose/coverage: positive encoding and fixup test for MSA conditional branches `bnz.*`, `bz.*`, `bnz.v`, and `bz.v`, using both immediate targets and symbolic targets.
- Notes: Important integration detail is automatic delay-slot `nop` emission in the printed output. The symbolic cases also check `fixup_Mips_PC16`, so this file spans parser, encoder, branch semantics, and relocation generation.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_ctrlregs.s`
- Purpose/coverage: encoding checks for MSA control-register moves `cfcmsa` and `ctcmsa`, verifying both named control registers (`$msair`, `$msacsr`, etc.) and numeric aliases.
- Notes: This file is effectively the mapping table for MSA control register names to encoded selectors. It is useful when debugging register-name tables rather than instruction logic.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_dlsa.s`
- Purpose/coverage: positive encoding test for `dlsa` with immediate shifts 1 through 4 in MSA-enabled 64-bit mode.
- Notes: This is a very focused scalar-instruction coverage file living under the MSA directory because the test runs with `-mattr=+msa`. It complements the invalid range checks in `invalid-64.s`.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm.s`
- Purpose/coverage: encoding checks for element extraction/broadcast/move operations like `copy_s.*`, `copy_u.*`, `sldi.*`, `splati.*`, and `move.v`.
- Notes: This file is useful for learning MSA element-index syntax and the distinction between scalar extraction and vector splat. It also covers both signed and unsigned copy forms.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insert.s`
- Purpose/coverage: encoding checks for scalar-to-vector element insertion instructions `insert.b`, `insert.h`, and `insert.w`.
- Notes: Small focused file for non-64-bit insert forms. It pairs with the MSA64-specific `insert.d` file and the vector-to-vector `insve.*` file.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insert_msa64.s`
- Purpose/coverage: MSA64-only encoding check for `insert.d`.
- Notes: Like `fill.d`, this isolates the 64-bit lane form so it cannot be masked by the 32-bit suite. It is a narrow but necessary coverage point for element insertion.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insve.s`
- Purpose/coverage: encoding checks for vector element insertion from another vector via `insve.b/h/w/d`.
- Notes: This complements the invalid tests that require the source index to be `[0]`. It is the positive oracle for that syntax and encoding family.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_msa64.s`
- Purpose/coverage: MSA64-only positive test for `copy_s.d`.
- Notes: Another tiny 64-bit element-form regression. It helps keep the parser/encoder distinction between `.w`/`.d` extraction forms explicit.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i10.s`
- Purpose/coverage: encoding checks for 10-bit signed immediate vector loads `ldi.b/h/w/d`.
- Notes: This is a compact immediate-format oracle. It pairs well with the invalid MSA suite, which checks the exact `-1025..1024` bounds these encodings rely on.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i5.s`
- Purpose/coverage: encoding checks for many 5-bit immediate MSA operations, including `addvi/subvi`, `ceqi`, `clei_*`, `clti_*`, `maxi_*`, and `mini_*`.
- Notes: This file is useful for signed-vs-unsigned immediate semantics across element widths. It complements `test_bit.s` and `test_i8.s` to cover most compact immediate classes used by MSA ALU ops.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i8.s`
- Purpose/coverage: encoding checks for 8-bit immediate MSA ops such as `andi.b`, `bmnzi.b`, `bmzi.b`, `bseli.b`, `nori.b`, `ori.b`, `shf.*`, and `xori.b`.
- Notes: This is the main immediate-8 coverage file for byte-oriented mask/select/shuffle families. Study note: `shf.*` uses the same immediate width across lane sizes, unlike many other MSA immediate groups.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_lsa.s`
- Purpose/coverage: positive encoding test for scalar `lsa` shifts 1 through 4 in MSA-enabled 32-bit mode.
- Notes: It mirrors `test_dlsa.s` for the 32-bit addressing form. Together they pin the shift-encoding field layout across word and doubleword variants.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_mi10.s`
- Purpose/coverage: encoding checks for MSA memory loads `ld.b/h/w/d` across boundary offsets, including negative, zero, middle, and maximum aligned values for each element size.
- Notes: This is a practical companion to the invalid memory-offset tests. It clarifies the signed offset range and alignment rules implied by the diagnostics in `msa/invalid.s`.

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_vec.s`
- Purpose/coverage: encoding checks for whole-vector logical/select instructions `and.v`, `bmnz.v`, `bmz.v`, `bsel.v`, `nor.v`, `or.v`, and `xor.v`.
- Notes: Small but foundational coverage for MSA vector boolean operations. It is useful when separating `.v` whole-vector ops from lane-width-specific integer or FP forms.

## `sources/llvm-project/llvm/test/MC/Mips/mt/abiflag.s`
- Purpose/coverage: object-only regression ensuring enabling the MT ASE via `-mattr=+mt` records `MT (0x40)` in `.MIPS.abiflags`.
- Notes: This is ABI metadata coverage for the MT extension. It has almost no source body because the interesting behavior is entirely in the emitted flags.

## `sources/llvm-project/llvm/test/MC/Mips/mt/invalid-wrong-error.s`
- Purpose/coverage: documents current poor diagnostics for malformed `mftr`/`mttr` syntax under MT, expecting `unexpected token in argument list`.
- Notes: Like the MIPS r6 wrong-error files, this is a known-issue baseline rather than ideal behavior. It specifically targets memory-like `0($4)` misuse in place of register operands.

## `sources/llvm-project/llvm/test/MC/Mips/mt/invalid.s`
- Purpose/coverage: negative operand tests for MT instructions `dmt`, `emt`, `dvpe`, and `evpe`, ensuring bad scalar/register/memory forms are rejected.
- Notes: The file explicitly leaves `mftr/mttr` invalid coverage as a `FIXME`, which is handled by neighboring alias-specific files instead. It is a narrow operand-validator suite, not full MT coverage.

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid-wrong-error.s`
- Purpose/coverage: wrong-error baseline for malformed high-level MT aliases like `mftc0`, `mftgpr`, `mftlo`, `mfthi`, `mftacx`, `mftdsp`, `mftc1`, `mfthc1`, and `cftc1` when given memory-like operands.
- Notes: This file isolates alias-parser diagnostics from the raw `mftr/mttr` mnemonics. It matters because aliases can fail in different parser stages than the base instruction.

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid.s`
- Purpose/coverage: negative operand and immediate-range tests for MT alias instructions, checking invalid memory operands, extra operands, wrong register classes, and 3-bit immediate bounds for `mftc0`.
- Notes: This is the main correctness guard for alias validation, complementing the wrong-error file. Good study point: aliases map to raw `mftr`/`mttr` fields but keep their own operand-shape rules.

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases.s`
- Purpose/coverage: positive alias lowering suite mapping many user-facing MT aliases (`mftc0`, `mftgpr`, `mftlo`, `mfthi`, `mftacx`, `mftdsp`, `mftc1`, `mfthc1`, `cftc1`, and `mtt*` counterparts) to canonical `mftr`/`mttr` encodings.
- Notes: This is the key reference for selector/register-field mapping inside MT transfer aliases. It is especially useful because the checked printed form shows the exact normalized `mftr`/`mttr` operand tuple.

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-reserved-valid.s`
- Purpose/coverage: verifies that `mftr`/`mttr` forms using values marked reserved in documentation are still accepted, matching GAS behavior.
- Notes: This is compatibility coverage rather than spec-purity coverage. It prevents LLVM from becoming stricter than existing assembler practice for reserved selector/register combinations.

## `sources/llvm-project/llvm/test/MC/Mips/mt/module-directive-invalid.s`
- Purpose/coverage: negative test showing `.module mt` is illegal after prior code/state (`.set nomips16`), yielding `.module directive must appear before any code`.
- Notes: This is the MT-specific specialization of the generic module-ordering rule. It guards extension enabling via `.module` from being applied too late in the stream.

## `sources/llvm-project/llvm/test/MC/Mips/mt/module-directive.s`
- Purpose/coverage: checks that `.module mt` sets the MT ASE bit in `.MIPS.abiflags` and is re-emitted in assembly output.
- Notes: This file contrasts with `mt/set-directive.s`, which does not set the ABI flag. Integration role: confirms `.module` changes object metadata, not just textual state.

## `sources/llvm-project/llvm/test/MC/Mips/mt/set-directive.s`
- Purpose/coverage: verifies `.set mt` is printed in assembly output but does not set the MT ASE bit in `.MIPS.abiflags`.
- Notes: The distinction between `.set mt` and `.module mt` is the whole point. This is valuable when debugging why extension state appears accepted during assembly but does not propagate to ABI metadata.

## `sources/llvm-project/llvm/test/MC/Mips/mt/valid.s`
- Purpose/coverage: positive encoding suite for MT instructions including `dmt`, `emt`, `dvpe`, `evpe`, `fork`, `yield`, and raw `mftr`/`mttr` forms.
- Notes: It complements the alias file by testing the base transfer instruction directly. Study note: the checked canonical printout makes selector values and functional submodes visible (`sel`, `u`, `h`-like fields encoded as numeric operands).

## `sources/llvm-project/llvm/test/MC/Mips/mul-macro-variants.s`
- Purpose/coverage: macro-expansion and encoding test for `mul`, `mulo`, `mulou`, `dmul`, `dmulo`, and `dmulou` across CPUs and with/without `-mattr=use-tcc-in-div`, checking either `break`-based overflow checks or trap (`tne`) variants.
- Notes: This is one of the more behavior-rich macro tests in the set: it validates alias lowering, temp register materialization for immediates, overflow detection sequences, and attribute-controlled expansion strategy. It is important integration coverage because it spans parser, macro expander, encoder, and control-flow side effects.

## `sources/llvm-project/llvm/test/MC/Mips/nabi-regs.s`
- Purpose/coverage: verifies ABI-dependent symbolic register naming for `a4`-`a7` and shifted `t*` names under O32/O64 vs N32/N64.
- Notes: It uses the same instructions across multiple ABI selections and checks printed register numbers, so this is a register-name table regression rather than opcode coverage. Good study note: the file explains the NABI rationale directly in comments.

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg-cmdarg.s`
- Purpose/coverage: tests command-line `+fp64,+nooddspreg` behavior, expecting no `.module nooddspreg` in assembly, specific `.MIPS.abiflags` bytes in O32, and explicit errors for ABIs where `-mno-odd-spreg` is unsupported.
- Notes: This is both metadata and command-line validation coverage. The invalid cases make clear that nooddspreg is ABI-constrained, not merely an instruction-selection preference.

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg-error.s`
- Purpose/coverage: ensures `.module nooddspreg` triggers operand-level errors when odd FPU registers are used (`add.s $f1, $f2, $f5`).
- Notes: This is a direct semantic restriction test, not just metadata emission. It checks two source locations on one line, so it is sensitive to exact diagnostic placement.

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg.s`
- Purpose/coverage: positive assembly/object test for `.module nooddspreg`, verifying emitted assembly, exact `.MIPS.abiflags` bytes, and ABI rejection on N32/N64 where the directive is not allowed.
- Notes: This complements the command-line nooddspreg test by covering source-level directive handling. The invalid message explicitly names the ABI precondition, which is useful when debugging frontend state vs target ABI resolution.

## `sources/llvm-project/llvm/test/MC/Mips/oddspreg.s`
- Purpose/coverage: checks `.module oddspreg` emission and exact `.MIPS.abiflags` contents across O32, N32, and N64, while also assembling an instruction using odd FP registers.
- Notes: This is the positive counterpart to the nooddspreg tests. It is a good reference for how ABI flag bytes differ across ABIs even when the same directive text is used.

## `sources/llvm-project/llvm/test/MC/Mips/pr11877.s`
- Purpose/coverage: minimal assembly for a chained symbol assignment case (`g = h`, `h = i`) with `.long g`, intended to assemble without error.
- Notes: This is likely a parser/expression-resolution regression test. Its value is in proving symbol alias resolution handles forward references and cycles of simple assignments in the expected order.

## `sources/llvm-project/llvm/test/MC/Mips/private-prefix.s`
- Purpose/coverage: checks private temporary label prefix differences by ABI, expecting `$tmp0` for O32 and `.Ltmp0` for N32/N64 during `li.d` expansion.
- Notes: This is printer/macro-expansion coverage with ABI-sensitive symbol naming. It matters for compatibility with downstream tools that may inspect temp labels in assembly output.

## `sources/llvm-project/llvm/test/MC/Mips/ptr-size.s`
- Purpose/coverage: DWARF regression asserting `addr_size` is 4 for O32/N32 and 8 for N64.
- Notes: This is debug-info metadata coverage via `llvm-dwarfdump`, not instruction behavior. It ties MIPS ABI selection directly to emitted DWARF unit properties.

## `sources/llvm-project/llvm/test/MC/Mips/r-mips-got-disp.s`
- Purpose/coverage: object-level relocation test ensuring `%got_disp(shl)` produces an `R_MIPS_GOT_DISP` relocation in a PIC-style MIPS64 function using `%gp_rel`, `%got_page`, `%call16`, and `%got_ofst`.
- Notes: This is a realistic ABI/linker integration sample, not a toy instruction test. It exercises multiple relocation syntaxes in one function, but only `GOT_DISP` is checked explicitly.

## `sources/llvm-project/llvm/test/MC/Mips/r5900-fpu.s`
- Purpose/coverage: positive encoding suite for the R5900 single-precision-only FPU subset, covering arithmetic, conversions, supported compares, FP branches, loads/stores, GPR/FPR moves, and control-register moves.
- Notes: The comments clearly delimit unsupported or not-yet-enabled R5900-specific accumulator/min-max/3-operand `rsqrt.s` instructions as TODOs, so this file is both coverage and scope documentation. It is especially useful because R5900 diverges from mainstream MIPS FP capabilities, and the test keeps that subset explicit.
