## `sources/llvm-project/llvm/test/MC/Mips/macro-dremu.s`
- Purpose: MC regression test for `dremu` macro expansion on MIPS64, especially divide-by-zero handling and immediate materialization.
- Key config: runs `llvm-mc` with `-mcpu=mips64`; compares `-mattr=+use-tcc-in-div` vs default. `CHECK-NOTRAP` expects `bne`/`break 7`; `CHECK-TRAP` expects `teq ..., 7`.
- Important symbols: implicit temp labels `.Ltmp0/.Ltmp1`, scratch `$1`, result via `mfhi`.
- Integration role: validates assembler macro lowering choices for 2-operand and 3-operand forms, zero/one constants, large immediates, and `$0` destinations.
- Risks/study notes: trap mode only changes zero-divisor guard, not quotient/remainder sequence; constants `1` optimize to zero remainder via `or`; `$0` destination still emits divide in some forms, so tests ensure side-effect preservation.

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-64bit.s`
- Purpose: exhaustive `la` macro test for 64-bit address/immediate synthesis on `mips64r2` and `mips64r6`.
- Key config: covers bare constants, base+offset forms, symbolic addresses, `extern_sym`, `.option pic0`, and addend variants `+8/-8`.
- Important symbols: `%highest/%higher/%hi/%lo` relocation families, `dsll/dsll32/dsrl32`, `daddu`, scratch `$1` when destination aliases base.
- Integration role: checks exact instruction selection for 64-bit constant decomposition and non-PIC absolute symbol address formation.
- Risks/study notes: aliasing cases like `la $5, extern_sym($5)` force full scratch-register build; N64-style relocation stacking is central ABI-sensitive behavior here.

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-bad.s`
- Purpose: negative/diagnostic coverage for `la` when the operand exceeds 32-bit immediate rules in O32/N32, and warning behavior in N64.
- Key config: runs O32, N32, N64 separately; expects hard errors for `0x100000000` in O32/N32 and warnings in N64.
- Important symbols: `symbol` line checks that symbolic `la` warns in N64 but not N32.
- Integration role: locks ABI-dependent diagnostics, not codegen.
- Risks/study notes: this file documents a semantic split between “load immediate/address” and “load 64-bit address” warning policy.

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-pic.s`
- Purpose: PIC-mode `la` expansion coverage across O32, N32, and XGOT variants.
- Key config: `.option pic2`; runs with/without `-mattr=+xgot`; comments note N64 is intentionally unsupported because `la` is not converted to `dla`.
- Important symbols: `%got`, `%got_hi/%got_lo`, `%got_disp`, `%call16`, `%call_hi/%call_lo`, `$gp`, special handling for `$25`, local labels `1f/2f`, and local/global symbols.
- Integration role: validates GOT/call relocation selection and register-allocation behavior under PIC, including base-register addition and `$25` call-target conventions.
- Risks/study notes: XGOT vs non-XGOT relocation forms diverge materially; comments record a known FIXME for N32+XGOT local-label handling.

## `sources/llvm-project/llvm/test/MC/Mips/macro-la.s`
- Purpose: non-PIC `la` macro coverage for 32-bit and N32 targets, for constants, base+offset forms, and symbolic addresses.
- Key config: O32 and N32 check prefixes; comment notes N64 is not yet handled via `dla`.
- Important symbols: `addiu`, `lui`, `ori`, `addu`, `%hi/%lo`, local label `1f`, scratch `$1` when destination is reused as base.
- Integration role: establishes the baseline absolute-address lowering rules that PIC and 64-bit variants build on.
- Risks/study notes: immediate range boundaries (`0x7fff/0x8000`, negative 16-bit cases) are heavily exercised because they drive `addiu` vs `ori/lui` selection.

## `sources/llvm-project/llvm/test/MC/Mips/macro-ld-sd.s`
- Purpose: tests `ld`/`sd` macro behavior on 32-bit MIPS, microMIPS, and native 64-bit MIPS.
- Key config: runs MIPS32r2, microMIPS r2/r6, and MIPS64 n32/n64.
- Important symbols: on 32-bit targets `ld` lowers to paired `lw`, `sd` to paired `sw`; ordering changes when base equals destination (`ld $8, 0($8)` loads high word first into `$9`).
- Integration role: verifies ABI/toolchain-visible pseudo-instruction expansion for 64-bit memory access on non-64-bit ISAs.
- Risks/study notes: aliasing load/store cases are the interesting hazard; microMIPS gets separate encodings but same logical expansion.

## `sources/llvm-project/llvm/test/MC/Mips/macro-li-bad.s`
- Purpose: diagnostic test for `li` rejecting 64-bit immediates beyond 32-bit range.
- Key config: runs 32-bit and 64-bit triples/ABIs, but both expect `expected 32-bit immediate`.
- Important symbols: single failing case `li $5, 0x100000000`.
- Integration role: locks parser/semantic validation for `li`, separate from `la`.
- Risks/study notes: even on 64-bit triples, `li` here is defined as 32-bit immediate-only at the assembler macro layer.

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.d.s`
- Purpose: tests `li.d` macro expansion for loading double-precision bit patterns into GPRs and FPRs across O32/N32/N64 and PIC/non-PIC.
- Key config: broad matrix over ABI, PIC, and CPU; O32 special-cases MIPS32r2 for `mthc1`.
- Important symbols: literal pools in `.rodata` with `.8byte`, temporary labels, `%hi/%lo` vs `%highest/%higher/...`, `%got`, `ldc1`, `dmtc1`, `mtc1/mthc1`.
- Integration role: validates both constant folding for encodable doubles (`0`, `1.0`, `1.5`, `2.5`) and literal-pool fallback for general values.
- Risks/study notes: O32 GPR form uses paired 32-bit regs, whereas N32/N64 use single 64-bit moves; FPR path depends on ISA support (`mthc1` vs `dmtc1`).

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.s`
- Purpose: scalar `li` macro expansion test for integer immediates on 32-bit and 64-bit triples.
- Key config: same checks across mips32r2/r6 and mips64r2/r6.
- Important symbols: `addiu`, `ori`, `lui`, plus unary bitwise complement cases like `~0x80000001`.
- Integration role: baseline immediate-materialization coverage for assembler macros.
- Risks/study notes: boundaries around signed 16-bit vs upper-half-only constants are the core decision points; complement expressions prove the assembler folds unary operators before macro lowering.

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.s.s`
- Purpose: tests `li.s` for single-precision constants into GPRs and FPRs across ABIs and PIC modes.
- Key config: O32/N32/N64 with and without `-position-independent`.
- Important symbols: direct bit-pattern materialization with `lui/ori`, literal pools in `.rodata` with `.4byte`, `%got`/`%hi`/`%highest` relocation paths, `lwc1`, `mtc1`.
- Integration role: single-precision analogue of `li.d`, but many common constants fit directly into 32 bits and avoid literal pools for GPR destinations.
- Risks/study notes: GPR `li.s` is pure integer bit-pattern synthesis; FPR `li.s` uses memory load for most nontrivial values rather than synthesize-and-move.

## `sources/llvm-project/llvm/test/MC/Mips/macro-rem.s`
- Purpose: signed `rem` macro expansion test on MIPS32 with and without trap-on-div-zero mode.
- Key config: `-mattr=+use-tcc-in-div` toggles `teq` vs `bnez`+`break`.
- Important symbols: `div`, `mfhi`, temp labels `$tmp0/$tmp1`, scratch `$1`, `move` optimization for divisors `1` and `-1`.
- Integration role: validates signed remainder pseudo semantics for register/register and register/immediate forms.
- Risks/study notes: signed special-casing differs from unsigned `remu`: divisor `-1` collapses to zero remainder here.

## `sources/llvm-project/llvm/test/MC/Mips/macro-remu.s`
- Purpose: unsigned `remu` macro expansion coverage on MIPS32.
- Key config: same trap/nontrap matrix as `macro-rem.s`.
- Important symbols: `divu`, `mfhi`, `$tmp0/$tmp1`, scratch `$1`; unlike signed `rem`, divisor `-1` is materialized and used as `0xffffffff`.
- Integration role: checks unsigned remainder semantics and constant handling.
- Risks/study notes: the contrast with `rem` on `-1` is intentional and ABI-visible; `$0` destinations still preserve divide side effects.

## `sources/llvm-project/llvm/test/MC/Mips/macro-saa.s`
- Purpose: tests `saa` macro addressing expansion for Octeon+ in 32-bit vs 64-bit modes.
- Key config: runs `-mcpu=octeon+` on `mips` and `mips64`; later switches to `.option pic2`.
- Important symbols: `addiu` vs `daddiu`, `%hi/%lo` vs `%highest/%higher/...`, `%got` / `%got_disp`, scratch `$1`.
- Integration role: validates that memory-form pseudo syntax is lowered to address computation plus real `saa ($reg)`.
- Risks/study notes: PIC lowering differs sharply between 32-bit and 64-bit; the atomic opcode itself is stable while address formation changes.

## `sources/llvm-project/llvm/test/MC/Mips/macro-saad.s`
- Purpose: 64-bit-only version of `saa` coverage for `saad`.
- Key config: only `mips64` Octeon+ is tested; includes `.option pic2`.
- Important symbols: `daddiu`, full 64-bit `%highest/%higher/%hi/%lo` sequence, `%got_disp`, scratch `$1`.
- Integration role: verifies memory operand macro lowering for the 64-bit atomic add-doubleword form.
- Risks/study notes: no 32-bit fallback exists here, so this file is effectively validating native 64-bit address materialization around a fixed opcode.

## `sources/llvm-project/llvm/test/MC/Mips/macro-seq.s`
- Purpose: tests `seq` pseudo lowering for register/register, register/immediate, and unary forms on MIPS32 and MIPS64.
- Key config: compares CPU-dependent `addiu` vs `daddiu` when synthesizing negative immediates.
- Important symbols: `sltiu`, `xor/xori`, `lui`/`ori`, and zero-special cases.
- Integration role: captures boolean-equality synthesis patterns used by the assembler.
- Risks/study notes: equality against zero is optimized to `sltiu reg, src, 1`; large immediates require scratch `$1`.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sge.s`
- Purpose: tests `sge`/`sgeu` pseudo expansion for 32-bit immediates and register forms.
- Key config: runs on MIPS1 and MIPS64, but instruction patterns are shared except where immediates need synthesis.
- Important symbols: `slt/sltu`, `slti/sltiu`, `xori 1`, and `lui`/scratch `$1` for `0x10000`.
- Integration role: verifies “greater or equal” is implemented as negated `<`.
- Risks/study notes: unary forms (`sge $4, imm`) use scratch `$1`; boolean inversion via `xori 1` is the core pattern.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sge64.s`
- Purpose: 64-bit immediate extension of `sge/sgeu` pseudo testing.
- Key config: MIPS32 must reject with missing CPU feature; MIPS64 must synthesize `0x100000000`.
- Important symbols: `ori 32768` + `dsll 17` to build `1<<32`, then `slt/sltu` plus `xori 1`.
- Integration role: validates that 64-bit immediates in comparison pseudos are gated on 64-bit ISA support.
- Risks/study notes: tests both binary and unary pseudo forms; rejection message is part of the contract.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sgt.s`
- Purpose: tests `sgt/sgtu` pseudo lowering.
- Key config: runs on MIPS1 and MIPS64.
- Important symbols: reversed `slt/sltu` operand ordering; immediates use `addiu` synthesis into destination or scratch `$1`.
- Integration role: verifies “greater than” is implemented as flipped `<`.
- Risks/study notes: immediate forms clobber destination early by materializing the constant there when legal.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sgt64.s`
- Purpose: 64-bit immediate coverage for `sgt/sgtu`.
- Key config: MIPS32 rejection vs MIPS64 acceptance, mirroring `macro-sge64.s`.
- Important symbols: `ori` + `dsll 17` build `0x100000000`; then `slt/sltu`.
- Integration role: locks 64-bit immediate pseudo support and diagnostics.
- Risks/study notes: unary forms need scratch `$1`; binary forms can synthesize directly into destination.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sle.s`
- Purpose: tests `sle/sleu` pseudo lowering.
- Key config: MIPS1 and MIPS64 both supported.
- Important symbols: `slt/sltu` with reversed ordering, then `xori 1`; immediate forms synthesize constants with `addiu`.
- Integration role: verifies “less or equal” as negated `>`.
- Risks/study notes: like `sge`, boolean inversion is explicit; immediate forms show when scratch `$1` is necessary.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sle64.s`
- Purpose: 64-bit immediate coverage for `sle/sleu`.
- Key config: MIPS32 rejection, MIPS64 acceptance.
- Important symbols: `ori 32768`, `dsll 17`, `slt/sltu`, `xori 1`.
- Integration role: same gating pattern as other `*64` pseudo-comparison tests.
- Risks/study notes: ensures 64-bit immediate synthesis works for less-or-equal pseudos, not just greater-than variants.

## `sources/llvm-project/llvm/test/MC/Mips/macro-sne.s`
- Purpose: tests `sne` pseudo lowering for register, zero, and immediate operands.
- Key config: MIPS32 vs MIPS64 only differ in `addiu`/`daddiu` for `-1`.
- Important symbols: `xor/xori`, `sltu $dst, $zero, $dst`, zero-special optimizations.
- Integration role: verifies boolean “not equal” synthesis.
- Risks/study notes: immediate `0` collapses to nonzero test; `-1` uses add-one then nonzero test instead of loading a full constant.

## `sources/llvm-project/llvm/test/MC/Mips/memory-offsets.s`
- Purpose: parser test for memory operand expressions accepted by `parseMemOperand`.
- Key config: MIPS32 assembly with arithmetic, bitwise, logical, shift, modulo, and symbol-containing expressions inside offsets.
- Important symbols: `__start`, `.ent/.end`, many `lw $31, ...($29)` cases, and final expression requiring `%hi/%lo` split relocation.
- Integration role: validates constant-folding and expression parsing in load/store operands, including when offset exceeds 16 bits and needs address materialization.
- Risks/study notes: logical `||` is intentionally exercised and folds to `1`; the last case proves symbol+constant expressions can trigger multi-instruction lowering.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-16-bit-instructions.s`
- Purpose: encoding test for documented 16-bit microMIPS instruction forms in little- and big-endian modes.
- Key config: dual-endian `llvm-mc -mattr=micromips`; includes auto-inserted nops after some control-flow instructions.
- Important symbols: compressed ALU, loads/stores, stack-pointer immediates, `li16`, `movep`, `jr16`, `beqz16/bnez16`, `b16`, `break16`, `sdbbp16`.
- Integration role: ensures opcode selection and byte order for the 16-bit subset.
- Risks/study notes: some source mnemonics (`b`) canonicalize to `b16`; control-flow encodings include delay-slot/nop behavior in output expectations.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-alias.s`
- Purpose: object-file metadata test that aliases preserve the microMIPS symbol marking.
- Key config: emits object then checks symbols with `llvm-readobj --symbols`.
- Important symbols: function label `f`, object label `o`, aliases `bar = f` and `foo = o`, symbol `Other` field `0x80`.
- Integration role: validates ELF symbol annotation propagation through aliases, not instruction encoding.
- Risks/study notes: toggles `.set micromips` / `.set nomicromips` around definitions to prove the alias inherits the defining symbol’s ISA mode.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-alu-instructions.s`
- Purpose: broad microMIPS ALU encoding test, including aliases/canonicalization and endian differences.
- Key config: dual-endian microMIPS assembly; mixes real instructions and aliases like `move`, `not`, immediate forms, and `addiupc`.
- Important symbols: arithmetic/logical ops, multiply/divide family, `addiupc`, and small-immediate encodings.
- Integration role: baseline encoding regression suite for the microMIPS ALU space.
- Risks/study notes: several source aliases intentionally canonicalize in output (`add` with immediate -> `addi`, `move` -> `or`-family encoding semantics); `addiupc` boundary values are explicitly tested.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-ase-directive.s`
- Purpose: verifies `.set micromips` sets the correct ELF architecture attribute.
- Key config: emits object and inspects attributes with `llvm-readobj -A`.
- Important symbols: `_Z3foov`, `.ent`, `.set micromips`, expected attribute `microMIPS (0x800)`.
- Integration role: ensures assembler directives feed object metadata correctly.
- Risks/study notes: minimal code; the test is about emitted attributes, not codegen.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-bad-branches.s`
- Purpose: negative test for branch range and alignment diagnostics in microMIPS.
- Key config: runs with microMIPS enabled; checks many branch classes including integer, FP, and 16-bit compressed branches.
- Important symbols: errors `branch to misaligned address` and `branch target out of range`.
- Integration role: validates fixup-range checking and alignment rules across all branch encodings.
- Risks/study notes: values are chosen around exact boundaries; `beqz16` has a much smaller range than full-width branches.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-branch-fixup.s`
- Purpose: relocation-kind test for microMIPS branch fixups in assembly output and ELF relocations.
- Key config: checks `-show-encoding` fixup comments and `llvm-readobj -r` relocation tables.
- Important symbols: `fixup_MICROMIPS_PC7_S1`, `PC10_S1`, `PC16_S1`; label `bar`; mix of 16-bit and 32-bit branch forms.
- Integration role: ensures assembler chooses correct relocation/fixup kinds per branch encoding width.
- Risks/study notes: some branches expect 16-bit nops, others 32-bit inserted nops, so instruction-size context matters.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-branch-instructions.s`
- Purpose: encoding test for common microMIPS branch instructions in both endian modes.
- Key config: microMIPS only; checks inserted nops after delay-slot branches.
- Important symbols: `b`, `beq`, `bgez`, `bgezal`, `bltzal`, `bgtz`, `blez`, `bne`, `bal`, `bgezals`, `bltzals`.
- Integration role: baseline encoding coverage for branch/control-flow opcode forms.
- Risks/study notes: branch-likely-style `...als` forms differ in trailing nop width from some other branches.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-control-instructions.s`
- Purpose: encoding and MCInst-name coverage for microMIPS control/system instructions.
- Key config: uses `-show-inst` to verify mnemonic-to-MCInst mapping as well as bytes.
- Important symbols: `sdbbp`, `rdhwr`, `cache/pref`, `ssnop/ehb/pause`, `break`, `syscall`, `eret/deret`, `di/ei`, `wait`, TLB ops, `prefx`.
- Integration role: validates privileged/control opcode encodings and internal instruction selection.
- Risks/study notes: comments explicitly ensure no synthetic `.set push/pop` noise appears around `rdhwr`; immediate-bearing `break/syscall/wait` forms are included.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-diagnostic-fixup.s`
- Purpose: error-path test for out-of-range microMIPS PC16 fixups during object emission.
- Key config: `-filetype=obj`; two branches to the same far label ensure the diagnostic is recoverable/nonfatal across multiple instructions.
- Important symbols: `.space 65536 - 6` creates overflow distance; label `foo`.
- Integration role: verifies post-layout fixup-range diagnostics, not parse-time errors.
- Risks/study notes: comment documents the `-6` adjustment as branch plus auto-inserted nop size.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid-wrong-error.s`
- Purpose: regression test for DSP instructions that are rejected but historically produced misleading diagnostics.
- Key config: microMIPS + DSP on `mips32r6`.
- Important symbols: `wrdsp $5, 128` should report missing CPU feature; `wrdsp $5, -1` should report bad 7-bit unsigned immediate.
- Integration role: diagnostic-quality coverage for operand validation vs feature gating.
- Risks/study notes: the file is explicitly about error specificity, not acceptance.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid.s`
- Purpose: invalid-operand tests for microMIPS DSP immediates and removed instructions.
- Key config: microMIPS + DSP on `mips32r6`.
- Important symbols: `repl.ph`, `shll.*`, `shra.*`, `shrl.qb`, `shilo`, `bposge32`; some `FIXME` lines are intentionally disabled.
- Integration role: locks immediate-width diagnostics and feature removal behavior.
- Risks/study notes: comments show known validation gaps for some `uimm5` cases; `bposge32` is called out as removed in Release 6.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid-micromips32r3.s`
- Purpose: positive feature test proving `bposge32` is accepted on an older ISA level.
- Key config: `mips32r3` + microMIPS + DSP.
- Important symbols: single instruction `bposge32 342`.
- Integration role: complements the R6 invalid tests by pinning feature availability to CPU revision.
- Risks/study notes: very targeted; this is a feature-gating regression check.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid.s`
- Purpose: large positive encoding suite for microMIPS DSP Release 6 instructions.
- Key config: microMIPS + DSP on `mips32r6`, `.set noat`.
- Important symbols: extensive ALU, accumulator, extract/insert, shift, compare, saturating arithmetic, and DSP control ops (`wrdsp`, `rddsp`, `mfhi/mflo/mthi/mtlo` with accumulators).
- Integration role: canonical acceptance/encoding inventory for the DSP subset.
- Risks/study notes: many encodings are near-duplicates distinguished only by accumulator/immediate fields, so this file is primarily about exact opcode-field coverage.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/invalid.s`
- Purpose: invalid-operand and removed-feature tests for DSPR2-specific microMIPS instructions.
- Key config: microMIPS + DSPR2 on `mips32r6`.
- Important symbols: `balign`, `shra.qb`, `shrl.ph`, `append`, `mulsa.w.ph`, `mulsaq_s.w.ph`, `bposge32`.
- Integration role: guards operand-range checks and special register restrictions in DSPR2 parsing.
- Risks/study notes: some failures are semantic (`invalid operand for instruction`) rather than width-based immediates.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dspr2/valid.s`
- Purpose: positive encoding suite for microMIPS DSPR2 instructions.
- Key config: microMIPS + DSPR2 on `mips32r6`, `.set noat`.
- Important symbols: extends DSP coverage with additional halfword/byte arithmetic, packing, prepend/append, `balign`, `mulsa.w.ph`, extra compare variants, and DSP accumulator ops.
- Integration role: canonical encoding coverage for the DSPR2 extension set.
- Risks/study notes: overlaps substantially with DSP valid coverage but adds DSPr2-only mnemonics; useful to compare directly with the invalid file to see operand restrictions.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dspr3/valid.s`
- Purpose: positive feature-gating test for DSPR3-only `bposge32c`.
- Key config: microMIPS + DSPR3 on `mips32r6`.
- Important symbols: single instruction `bposge32c 342`.
- Integration role: minimal acceptance/encoding check for the DSPR3 addition.
- Risks/study notes: complements `bposge32` gating in DSP/DSPR2 files.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-el-fixup-data.s`
- Purpose: verifies microMIPS little-endian fixup data is written in microMIPS-specific byte order.
- Key config: assembles object, then disassembles with `llvm-objdump -d`.
- Important symbols: `bnez $9, lab1`, label `lab1`, expected bytes `09 b4 03 00`.
- Integration role: checks relocation/fixup byte layout, not just logical branch target computation.
- Risks/study notes: this is specifically about encoded byte order after fixup application, which differs from naïve little-endian expectations.

## `sources/llvm-project/llvm/test/MC/Mips/micromips-eva.s`
- Purpose: encoding and MCInst coverage for microMIPS EVA instructions.
- Key config: microMIPS + EVA on `mips32r2`, dual endian, `-show-inst`.
- Important symbols: `prefe`, `cachee`, `lle/sce`, endian-aware loads/stores (`swre/swle/lwre/lwle`), EVA byte/halfword/word memory ops (`lbe/lbue/lhe/lhue/lwe/sbe/she/swe`).
- Integration role: validates EVA extension opcode selection and byte ordering.
- Risks/study notes: many mnemonics differ only by endian/load-store flavor, so this file is mainly about correct opcode family mapping.
