## `sources/llvm-project/llvm/test/MC/Mips/dsp/invalid.s`
Negative MC test for base MIPS DSP parsing/validation under `-mattr=dsp`. It exercises immediate-range diagnostics for `extp*`, `extr*`, shift ops, `shilo`, `repl.*`, `rddsp`, and `wrdsp`, with `FileCheck` matching exact error classes like 3/4/5-bit unsigned and 6/10-bit signed/unsigned immediates. Dependency surface is `llvm-mc` error text only; risk is brittleness to wording/column changes, but it anchors operand validation behavior for DSP encodings.

## `sources/llvm-project/llvm/test/MC/Mips/dsp/valid.s`
Positive encoding coverage for a broad slice of DSP instructions under `-mattr=dsp`, using `llvm-mc -show-encoding | FileCheck`. Important symbols are the instruction spellings and dual forms such as accumulator/non-accumulator `madd/msub`, `mfhi/mflo`, `mthi/mtlo`, plus boundary examples like `extp 31`, `shilo 16`, and `wrdsp $5, 31` canonicalizing to the maskless spelling. Integration role is regression coverage for mnemonic parsing, operand forms, canonical printing, and exact byte encodings; risk is incomplete semantic coverage because this only checks assembled bytes, not execution or disassembly round-trip.

## `sources/llvm-project/llvm/test/MC/Mips/dspr2/invalid.s`
Negative assembler test for DSP R2-only instructions enabled by `-mattr=+dspr2`. It validates immediate bounds for `append`, `balign`, `precr_sra*.ph.w`, `prepend`, `shra*.qb`, and `shrl.ph`, ensuring R2 operand validators reject out-of-range literals with the expected bit-width message. Dependency is pure MC diagnostics; study note: this is specifically about added DSPR2 operand classes, not baseline DSP parsing.

## `sources/llvm-project/llvm/test/MC/Mips/dspr2/valid.s`
Large positive encoding matrix for DSPR2, extending the DSP baseline with R2-specific mnemonics like `addqh*`, `append`, `balign`, `cmpgdu.*`, `dpa*x*`, `mulq_s.w`, `precr_sra*`, `shra.qb`, `shrav.qb`, `subqh*`, and `subuh_r.qb`. It relies on `llvm-mc -mattr=dspr2` and `FileCheck` exact encodings, including canonical printing for register aliases and immediate endpoints. Integration role is feature-gate and encoding regression coverage for the R2 ASE; risk is maintenance cost because one file mixes many unrelated instruction families.

## `sources/llvm-project/llvm/test/MC/Mips/eh-frame.s`
Object-generation test for `.eh_frame` on MIPS/MIPS64, both endian variants and PIC/non-PIC modes. Key configuration axes are `--position-independent`, `--large-code-model`, 32-bit vs 64-bit triples, and checks for relocation type (`R_MIPS_32`, `R_MIPS_64`, `R_MIPS_PC32`) plus DWARF CIE/FDE augmentation bytes (`0B`, `0C`, `1B`) and data-alignment factors. Integration role is ensuring MC emits correct unwind-section relocation model and FDE pointer encoding; notable risk is coupling to exact `llvm-dwarfdump` formatting and current MIPS64 choice of `DW_EH_PE_pcrel|sdata4`.

## `sources/llvm-project/llvm/test/MC/Mips/elf-N32.s`
Focused relocation test for N32 ABI GP-relative negated expressions. The important path is `%hi(%neg(%gp_rel(foo+4)))` and `%lo(...)`, which should become paired `R_MIPS_GPREL16` with `R_MIPS_SUB` and `R_MIPS_HI16/LO16` in `.rela.text`. Integration role is verifying ABI-specific relocation composition for function prologue GP setup; risk is that it only covers one expression shape.

## `sources/llvm-project/llvm/test/MC/Mips/elf-N64.s`
N64 relocation production test using realistic PIC-style function code and string access. Important symbols/configuration are `.abicalls`, `.mdebug.abi64`, `%neg(%gp_rel(main))`, `%got_page($str)`, `%got_ofst($str)`, and `%call16(puts)`, with checks for `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, `.../LO16`, `R_MIPS_GOT_PAGE`, and `R_MIPS_GOT_OFST`. Integration role is coverage for N64 relocation packing/triple-reloc formatting; risk is that it asserts presence, not full relocation ordering around all call-site instructions.

## `sources/llvm-project/llvm/test/MC/Mips/elf-debug-section.s`
Section-header typing test for MIPS DWARF sections produced from assembly with `-g`. It verifies that `.debug_*` sections authored as `@progbits` are upgraded to `SHT_MIPS_DWARF`, including newer DWARF5 sections like `.debug_addr`, `.debug_loclists`, and `.debug_rnglists`. Integration role is ELF writer correctness for MIPS-specific debug section typing; risk is limited to section metadata, not contents.

## `sources/llvm-project/llvm/test/MC/Mips/elf-gprel-32-64.s`
Relocation test for `.gpdword` entries in `.rodata` under N64-style output. The jump table `$JTI0_0` with four `.gpdword ($BB0_n)` entries should yield four `R_MIPS_GPREL32/R_MIPS_64/R_MIPS_NONE` relocations in `.rela.rodata`. Integration role is validating GP-relative 32-bit data relocations in 64-bit ELF; study note: code body is only scaffolding to place the table.

## `sources/llvm-project/llvm/test/MC/Mips/elf-relsym.s`
Symbol-table test ensuring assembler-created local data labels survive as named symbols. Important symbols are `$CPI0_0`, `$CPI0_1`, `$.str`, and `$.str1`, referenced through `%got`/`%lo` access patterns in `foo1`. Integration role is checking that relocatable-symbol emission preserves constant-pool and string symbols for later relocation/link use; risk is no direct relocation assertion here.

## `sources/llvm-project/llvm/test/MC/Mips/elf-tls.s`
TLS relocation test across three TLS access styles. `f1`/`f2` use `%tlsgd(t1/t2)` with `__tls_get_addr`, while `f3` uses `%tlsldm(f3.i)` plus `%dtprel_hi/%dtprel_lo`; checks only require `R_MIPS_TLS_LDM`, `R_MIPS_TLS_DTPREL_HI16`, and `R_MIPS_TLS_DTPREL_LO16`. Integration role is verifying MC emits MIPS TLS relocations from assembler expressions; risk is partial coverage because `%tlsgd` relocations are not explicitly checked.

## `sources/llvm-project/llvm/test/MC/Mips/elf_basic.s`
Minimal ELF header sanity test across big/little-endian and 32/64-bit MIPS triples. It checks only ELF class/data encoding and one `OS/ABI` field in the LE64 case, so its purpose is smoke-testing target selection rather than full header policy. Low dependency surface; low risk, but narrow coverage.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags.s`
Exhaustive e_flags regression matrix for many CPUs, ABIs, PIC states, and `+nan2008`. Important configuration axes are `-mcpu`, `-target-abi`, `-position-independent`, and endianness/triple defaults; checks assert raw flag words such as `0x80000024` for N32 or `0x50001404` for MIPS32+NAN2008. Integration role is central policy coverage for MIPS ELF flag synthesis; risk is brittleness because every flag bit change requires mass updates.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_abicalls.s`
Single-case test that `.abicalls` sets the PIC/CPIC-related e_flags bits for `mips32` O32 output. It checks one raw flag value, `0x50001006`, matching GCC/GAS expectations. Integration role is narrow regression protection for directive-driven flag mutation.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips.s`
Tests that actual emitted microMIPS code causes the microMIPS e_flags bit to be set, while enabling `+micromips` with empty input does not. Important symbol/config is `.set micromips` plus a real `nop` under label `f`; checks compare `0x52001004` vs `0x50001004`. Study note: this distinguishes effective code emission from command-line capability.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_micromips2.s`
Companion to the prior test: toggling `.set micromips`/`.set nomicromips` without emitting any microMIPS instruction should leave e_flags unchanged. Purpose is ensuring mode switches alone do not mark the object as microMIPS. Risk is purely directive-state related.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_mips16.s`
Checks that emitting MIPS16 code via `.set mips16` sets the MIPS16-related ELF flag, producing `0x54001004`. Very small but important because code-model flags are derived from assembler mode, not only CLI options. Integration role is analogous to the microMIPS tests.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nan2008.s`
Directive test for `.nan 2008`. It verifies both object header flags (`0x50001404`) and assembly round-trip printing of `.nan 2008`. Integration role is ensuring NaN-mode state affects both emitted metadata and textual streamer output.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_nanlegacy.s`
Tests override semantics for NaN directives: `.nan 2008` followed by `.nan legacy` should clear the NAN2008 flag while still printing both directives in assembly output. Purpose is state-machine correctness for late directive overrides. Risk is small but important for assembler compatibility with GAS.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_noreorder.s`
Tiny directive-driven flag test for `.set noreorder`, expecting `0x50001005`. It isolates the reordering bit without PIC/microMIPS noise. Integration role is verifying assembler scheduling-mode state reaches ELF metadata.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic0.s`
Checks that `.abicalls` followed by `.option pic0` yields non-PIC-style flags (`0x50001004`). This is a policy regression test for explicit PIC mode override. Study note: it ensures `.option pic0` can cancel the `.abicalls` default.

## `sources/llvm-project/llvm/test/MC/Mips/elf_eflags_pic2.s`
Checks that `.option pic2` alone sets the PIC-related flag word `0x50001006`. It is the positive counterpart to `pic0.s`. Narrow integration role: assembler option handling into ELF flags.

## `sources/llvm-project/llvm/test/MC/Mips/elf_header.s`
Broad structured header/flags test using named `FileCheck` prefixes instead of raw hex. Important dimensions are ELF32 vs ELF64, endianness, ABI (`O32`, `N32`, `N64`), CPU arch tags (`EF_MIPS_ARCH_*`), `EF_MIPS_32BITMODE`, `EF_MIPS_CPIC`, optional `EF_MIPS_MACH_OCTEON`, and `EF_MIPS_NAN2008`; the many `FIXME` lines document unsupported or intentionally skipped combinations. Integration role is the readable high-level counterpart to `elf_eflags.s`; risk is large matrix complexity and duplicated policy coverage.

## `sources/llvm-project/llvm/test/MC/Mips/elf_reginfo.s`
Section-presence test for ABI-specific register info containers. N64 should emit `.MIPS.options` with `SHT_MIPS_OPTIONS`, while N32 should emit `.reginfo` with `SHT_MIPS_REGINFO`; checks also assert alignments and entry sizes. Integration role is ELF section-layout policy for legacy MIPS ABI metadata.

## `sources/llvm-project/llvm/test/MC/Mips/elf_st_other.s`
Symbol-table `st_other` test for microMIPS-marked functions. `f1` is assembled under `.set micromips` and should get `Other (0x80)`, while object `d1` and normal function `f2` remain `0`. Integration role is ensuring per-symbol ISA-mode tagging is applied only to executable microMIPS symbols.

## `sources/llvm-project/llvm/test/MC/Mips/end-directive.s`
Regression test that `.align` inside an `.ent`/`.end` function body does not break symbol sizing. Symbol `a` should still have `Value: 0x0` and `Size: 24`, showing `.end a` associates correctly despite the internal alignment directive. This guards parser/state handling around MIPS procedure directives.

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva-wrong-error.s`
Negative EVA gating test: many EVA-only memory/cache instructions are assembled without `+eva` across multiple CPUs and must report feature-disabled errors, not operand-shape errors. Important instructions include `cachee`, `lbe/lbue/lhe/lhue/lle/lwe`, `lwle/lwre`, `prefe`, `sbe/sce/she/swe`, `swle/swre`. Integration role is diagnostic precedence: feature checks should fire before offset/register validation.

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva.s`
Smaller no-EVA negative test for `tlbinv` and `tlbinvf` without `+eva`. It ensures removed/feature-gated TLB invalidation mnemonics report the generic “CPU feature not currently enabled” error across the same CPU matrix. Study note: unlike the previous file, this is zero-operand feature gating.

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid.s`
Negative EVA operand-validation test with `+eva` enabled on pre-R6. It checks immediate range on `cachee/prefe`, invalid register numbers for load/store EVA forms, and 9-bit signed offset bounds on `lle/lwe/sbe/sce/she/swe`. Integration role is operand checker coverage once the feature gate is satisfied.

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid_R6.s`
R6-specific negative EVA test. It combines feature rejection for EVA instructions removed in R6 (`lwle/lwre/swle/swre`) with still-valid operand validation for remaining EVA forms like `lle/lwe/sbe/sce/she/swe`. Study note: this file separates ISA-revision availability from general EVA availability.

## `sources/llvm-project/llvm/test/MC/Mips/eva/valid_R6.s`
Positive encoding coverage for EVA on `mips32r6`/`mips64r6` with `+eva`. It includes valid 9-bit offset examples for extended loads/stores, `cachee`, `prefe`, and R6-valid `tlbinv/tlbinvf`, while notably excluding removed `lwle/lwre/swle/swre`. Integration role is exact encoding and printing coverage for the R6 subset of EVA.

## `sources/llvm-project/llvm/test/MC/Mips/eva/valid_preR6.s`
Positive encoding coverage for EVA on pre-R6 CPUs with `+eva`. It overlaps with `valid_R6.s` but additionally includes `lwle/lwre/swle/swre`, proving those mnemonics are legal and encoded before R6. Useful study note: comparing this file with `valid_R6.s` shows the revision split more clearly than the invalid tests do.

## `sources/llvm-project/llvm/test/MC/Mips/expansion-j-sym-pic.s`
Macro-expansion test for `j symbol` under PIC mode, across O32/N32/N64 and microMIPS, plus ELF object verification. Core behavior is that PIC `j` to symbols expands to a branch (`b`) with PC-relative fixups/relocations rather than absolute `j`, with special cases for local, weak, global, section, temporary, forward-local, and numeric targets. Integration role is ensuring textual expansion and direct object emission agree; risk is heavy dependence on exact temp-label naming and relocation formatting.

## `sources/llvm-project/llvm/test/MC/Mips/expansion-jal-sym-pic.s`
Very large macro-expansion matrix for `jal symbol` in PIC mode across ABI widths, `+xgot`, and microMIPS, with both streamer and ELF-object checks. Important behaviors are selection among `%call16`, `%got`, `%got_disp`, `%call_hi/%call_lo`, `%got_hi/%got_lo`, addition of constant offsets, and emission of `.reloc ... R_MIPS_JALR` or `R_MICROMIPS_JALR`. Integration role is central coverage for ABI-aware call-sequence lowering; major risk is complexity and numerous `FIXME` sections documenting forward-local inconsistencies or unimplemented ideal forms.

## `sources/llvm-project/llvm/test/MC/Mips/expr1.s`
Expression parser test for instruction operands in standard and microMIPS modes. It checks arithmetic folding, nested parentheses, `%lo/%hi` around expressions involving `foo`, and error handling under `ERR` for malformed reloc-expression syntax. Integration role is parser/fixup formation correctness for expression-valued immediates, not relocation semantics in object files.

## `sources/llvm-project/llvm/test/MC/Mips/fixup-expr.s`
Tests fixup evaluation/range handling for literal and label-difference expressions in 16-bit immediate contexts. It distinguishes signed/unsigned behavior (`addiu`, `andi`, `slti`), confirms exact final disassembly values, and under `ERR` verifies out-of-range diagnostics for expressions like `v_32769` or `.L2-.L0+1`. Integration role is constant folding plus range validation after fixup evaluation.

## `sources/llvm-project/llvm/test/MC/Mips/forbidden-slot.s`
Scheduling/assembler test for forbidden slots on MIPS64R6. Under `.set noreorder`, a `beqzc` followed by `b` is emitted as written; under reorder mode the assembler inserts `nop` to avoid an invalid slot sequence before the branch. Integration role is hazard handling in MC layer rather than encoding.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/invalid.s`
Negative parser/validator test for the GINV ASE instructions `ginvi` and `ginvt` with `+ginv`. It checks too-few-operands, wrong operand classes, unexpected memory syntax, and 2-bit immediate range errors for `ginvt`. Integration role is precise operand grammar coverage for a small new feature surface.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/module-ginv.s`
Tests the `.module ginv` directive and resulting ABI flags emission. Assembly output should preserve `.module ginv`, and object attributes should show `ASEs` containing `GINV (0x20000)` in `MIPS ABI Flags`. Integration role is module-level feature declaration plumbing into ELF metadata.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/module-noginv.s`
Companion directive test for `.module noginv` when command-line `+ginv` is enabled. It verifies assembly prints `.module noginv` and the ABI flags omit the GINV ASE bit. Study note: this proves source directives can suppress feature metadata even if the assembler supports the instructions.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/set-ginv-directive.s`
Checks `.set ginv` enables instruction use and encodes `ginvi $4` correctly for 32/64-bit R6. Purpose is local feature-state toggling, narrower than `.module`. Dependency is `llvm-mc -show-encoding`.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/set-noginv-directive.s`
Negative counterpart to the prior file: `.set noginv` should disable GINV instruction acceptance even when `-mattr=+ginv` is present. It asserts the feature-disabled error on `ginvi $4, 2`. Integration role is local directive precedence over command-line feature state.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/valid-micromips.s`
Positive encoding test for `ginvi` and `ginvt` in microMIPS mode with `+micromips,+ginv`. It ensures the same logical instructions map to different microMIPS encodings. Integration role is ISA-mode-specific encoding coverage for the ASE.

## `sources/llvm-project/llvm/test/MC/Mips/ginv/valid.s`
Positive encoding test for normal MIPS `ginvi` and `ginvt` under `+ginv` on 32/64-bit R6. It complements the microMIPS and invalid cases by covering baseline encodings and operand printing. Small but complete for the non-microMIPS GINV surface shown here.

## `sources/llvm-project/llvm/test/MC/Mips/got-rel-expr.s`
Regression test that `%got()` accepts arithmetic expressions, specifically `%got($loc+0x10004)`. The expected object code shows the high offset split across `R_MIPS_GOT16 .data` with immediate `1`, then `%lo(...)` adds `4`. Integration role is expression normalization for GOT relocations.

## `sources/llvm-project/llvm/test/MC/Mips/hex-immediates.s`
Disassembly formatting test using `llvm-objdump --print-imm-hex`. It verifies decimal source immediates are rendered in hex in disassembly for `jal`, negative `addiu`, and positive memory offsets, while `lui $2, 2` is left unchecked. Integration role is output formatting, not assembly semantics.

## `sources/llvm-project/llvm/test/MC/Mips/higher-highest-addressing.s`
Relocation and constant-folding test for 64-bit `%higher`/`%highest` addressing. `test1` verifies emission of `R_MIPS_HIGHEST` and `R_MIPS_HIGHER`; `test2` checks the carry-adjust formulas for boundary constants and label differences by matching resolved immediates. Integration role is correctness of 64-bit multi-part address decomposition.

## `sources/llvm-project/llvm/test/MC/Mips/hilo-addressing.s`
Tests `%hi/%lo` semantics for constants and label differences. It verifies carry from low 16 bits into `%hi` for `0xdeadbeef`, constant-folded `%hi($L3-$L1)`/`%lo(...)` without relocations, and an error under `ERR` when the expression is not relocatable (`und-$L3`). Integration role is classic HI16/LO16 fixup policy and local-expression folding.

## `sources/llvm-project/llvm/test/MC/Mips/imm-operand-err.s`
Diagnostic test for using relocatable expressions where plain immediates are required. `ori` and `addiu` with `start` or `(start - .)` should report `unsupported relocation type` rather than generic parse errors. Integration role is error quality around immediate-vs-reloc expression misuse.

## `sources/llvm-project/llvm/test/MC/Mips/insn-directive.s`
Tests `.insn` behavior in normal and microMIPS modes, for symbols typed as both functions and objects. Important checks are `Other (0x80)` on symbols assembled in microMIPS mode, and that `.insn` clears saved labels so `foo` is not implicitly marked microMIPS even though following data resembles an instruction. Integration role is label-state management and symbol ISA tagging around raw-instruction/data emission.

## `sources/llvm-project/llvm/test/MC/Mips/instalias-imm-expanding.s`
Huge alias-expansion test for immediate forms of arithmetic/logical/comparison mnemonics in MIPS and microMIPS, with `-show-inst`. It verifies when aliases become single-immediate instructions (`addi`, `addiu`, `andi`, `ori`, `xori`, `slti`, `sltiu`) versus synthesized `lui`/`ori` plus register-register op, and it checks the final internal `MCInst` opcode names. Integration role is alias lowering correctness and cost model boundaries for literal sizes; risk is sheer breadth and redundancy.

## `sources/llvm-project/llvm/test/MC/Mips/instr-analysis.s`
Simple control-flow disassembly test with labels `foo`, `loc1`, `loc2`, `loc3`. It checks branch/jump target analysis and displayed resolved addresses for `jal`, `b`, `beq`, `bal`, and `j` in a small function. Integration role is objdump instruction-analysis correctness for local branch targets.

## `sources/llvm-project/llvm/test/MC/Mips/invalid-instructions-spellcheck.s`
Tests the mnemonic spell checker in different ISA/CPU configurations: microMIPS R2, microMIPS R6, and plain MIPS32R6. It validates when no suggestion should appear, when one or several close candidates should appear, and that the suggestion set is filtered by target-valid instructions (`swk` suggestions differ between R2/R6). Integration role is diagnostic usability with architecture-aware candidate pruning.

## `sources/llvm-project/llvm/test/MC/Mips/j-macro-insn.s`
Verifies that `j foo` remains a true `J`/`J_MM` in static mode but becomes a branch macro (`BEQ`/`BEQ_MM`) under `-position-independent`. The companion explicit `b foo` is present to compare emitted MCInst kinds. Integration role is macro selection based on PIC mode.

## `sources/llvm-project/llvm/test/MC/Mips/lit.local.cfg`
Lit configuration gate: if `Mips` is not in `config.root.targets`, the whole directory is marked unsupported. It has no test logic beyond target availability. Integration role is keeping these MC tests out of unsupported builds.

## `sources/llvm-project/llvm/test/MC/Mips/ll-expansion.s`
Comprehensive expansion test for `ll` across MIPS32/N32/N64 and pre-R6 vs R6, in static and PIC addressing forms. Key behaviors are direct encoding for encodable offsets, synthesized address materialization for large displacements, 64-bit symbol materialization via `HIGHEST/HIGHER/HI16/LO16`, R6-specific `aui`/`addiu`/`daddiu` sequences, and GOT/GOT_DISP paths under `.option pic2`. Integration role is address-lowering policy for load-linked, not just encoding; major study note is that R6 prefers explicit base computation plus `ll 0(base)` where earlier ISAs use wider offset forms directly.
