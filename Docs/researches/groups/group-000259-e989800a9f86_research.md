## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero.s`
Purpose: regression input for MIPS load-to-`$0` encodings, specifically `lb/lbu/lh/lhu/lw` with a large absolute displacement from `$2`. Important detail is the forced aligned zero padding (`.align 4,0` and `.space 16`), which supports disassembly-based checks; risk is mostly around special-casing writes to register zero or formatting oddities in `objdump`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld.s`
Purpose: exhaustive macro-expansion test for “doubleword memory access” forms under several aliases, with `ld` conditionally remapped to `sd`, `l.d`, `s.d`, `ldc1`, or `sdc1` via `ifdef`s. Key symbols are macro `ld`, macro `data`, `r4`/`$f4`, `data_label`, extern/common symbols, and the `forward` switch; integration role is broad coverage of immediate ranges, symbolic addends, base+offset forms, and forward-defined data, with risk around relocation selection, small-data handling, and ISA/FPU-specific macro rewriting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldpc-unalign.s`
Purpose: tests `ldpc` against aligned and unaligned PC-relative targets (`1f+4`, `2f`, `2f+4`) before and after an `.align 3`. Important study point is that the labels are deliberately arranged so some references cross alignment boundaries; risk is incorrect alignment diagnostics or wrong PC-relative fixup rounding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-1.s`
Purpose: stress 32-bit-mode handling of `ld/sd/lw/sw/la` with 64-bit-looking constants that are outside simple sign-extended 32-bit cases. Important configuration is plain `.text` with both register-indirect and absolute operand spellings; risk is silent truncation, wrong macro decomposition, or inconsistent acceptance across load/store/address pseudos.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3-1.s`
Purpose matches `ldstla-32-1.s` but under `.set mips3`, so the same large constants are checked when MIPS III features are explicitly enabled. Study note: this isolates ISA-level acceptance from generic 32-bit macro behavior; risk is mode-dependent expansion drift between default and `mips3`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3.s`
Purpose: boundary-value test for `ld/sd/lw/sw/la` under `.set mips3`, focusing on sign-extended 32-bit constants such as `0xffffffff80000000`, `0x7fffffff`, and `0xffffffff`. Important symbols are just the literal constants and `$2/$4`; risk is incorrect canonicalization of 32-bit immediates into 64-bit address forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32.s`
Purpose: default-ISA counterpart of `ldstla-32-mips3.s`, checking the same boundary constants without forcing `mips3`. Integration role is comparison coverage for assembler behavior that may differ when 64-bit-capable instructions are accepted only as macros; risk is inconsistent pseudo expansion or diagnostics versus the explicit-ISA variant.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-n64.s`
Purpose: n64-oriented test for `ld/sd/lw/sw/dla` using real 64-bit constants and 64-bit base addressing from `$3`. Important symbols are the literal operands and `dla`; risk is wrong decomposition of full-width constants or using 32-bit relocation logic where 64-bit synthesis is required.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-sym32.s`
Purpose: tests `dla/lw/sw/usw` over absolute 64-bit constants, symbol references, symbol+addend forms, and the `.set nosym32` / `.set sym32` toggle. Key symbols are `small_comm`, `big_comm`, `small_data`, `big_data`, `extern`, and section choices (`.sdata`, `.data`, `.comm`); risk is symbol-size-sensitive relocation choice and mode-dependent acceptance of 32-bit symbolic address assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/li-d.s`
Purpose: checks `li.d` macro expansion across ISA/FPU mode combinations, using values whose double representation exercises all-zero, upper-half-only, and lower-half-only cases. Important configuration is repeated `.set mips1/mips2/mips32r2/mips3` and `.set fp=32/64/xx`; risk is mode-specific register pairing or incorrect constant materialization for GPR vs FPR destinations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/li.s`
Purpose: compact regression test for integer `li` macro expansion over small, signed-boundary, and multi-instruction constants. Important values are `0`, `1`, `0x8000`, `-0x8000`, `0x10000`, and `0x1a5a5`; risk is only in constant-splitting rules and disassembly visibility.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lifloat.s`
Purpose: tests `li.d` and `li.s` macros with both GPR and FPR destinations for a nontrivial floating constant (`1.12345`). Important configuration is conditional extra `nop`s under `SVR4` and `XGOT` to normalize layout across targets; risk is target-dependent padding or different constant-pool addressing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lineno.s`
Purpose: line/debug info regression using a small hand-written function pair (`main`, `g`) preceded by raw data words. Important symbols/config are `.globl`, `.ent/.end`, `.frame`, `.mask`, `.fmask`, and conventional prologue/epilogue code; study note is that real code follows non-code `.word`s, which can expose line-number or function-boundary bugs.

## `sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-32.s`
Purpose: tests `llwp/scwp` operand parsing and macro expansion in 32-bit mode, including bare-register, immediate offset, `%lo(sync_mem)` and oversized constant forms. Key symbol is `sync_mem` in `.data`; risk is macro selection for pair-load/store atomic instructions and relocation handling when the address is symbolic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-64.s`
Purpose: 64-bit counterpart to `llpscp-32.s`, using `lldp/scdp` with the same operand patterns. Integration role is verifying that 64-bit pair-atomic pseudos behave like the 32-bit forms except for opcode family; risk is only ISA-width-specific parsing or expansion differences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-2.s`
Purpose: DWARF location test around consecutive `.loc` directives, branch-like instructions, and procedure metadata. Important symbols/config are `.file`, `.cfi_startproc`, `.ent`, `.type`, `.loc`, `bnez`, and `jr`; risk is that location state changes can be misplaced if the assembler swaps or folds instructions near control flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-3.s`
Purpose: minimal `.loc` regression using `prologue_end` and a single `nop`, likely to validate exact location-state emission without extra control-flow noise. Important configuration is `.file 1 "test.cpp"` and adjacent `.loc` directives; risk is incorrect prologue-end attachment or location duplication.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap.s`
Purpose: broader DWARF-2 location test for branch swapping across `jr`, `jalr`, and `jal` patterns. Important symbols are `.loc` markers at each move/jump pair and label `bar`; risk is that reordering of delay-slot instructions can desynchronize source locations from final instruction order.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2e.s`
Purpose: opcode acceptance suite for Loongson 2E extensions, covering integer `.g` ops, FPU fused ops, MMI/SIMD ops, fixed-point ops using FPR syntax, and MIPS5 paired-single instructions. Integration role is vendor-ISA coverage under `.set noreorder`; risk is alias collisions with standard MIPS mnemonics or target-feature gating mistakes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f-2.s`
Purpose: targeted test for the documented Loongson 2F NOP workaround, using explicit `nop` plus alignment that should trigger implicit padding. Important configuration is `.align 5` and `.p2align 4`; risk is assembler-inserted nop rewriting or target-specific padding policy.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f-3.s`
Purpose: targeted test for the Loongson 2F jump-instruction workaround, using `j`, `jr`, `jalr`, and `j` to an external label under `.set noreorder`. Important configuration includes `.set noat` around `jr $1`; risk is hazard workaround insertion interfering with raw encoding or register-usage rules.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f-mmi.s`
Purpose: Loongson 2F MMI subset test, focused on SIMD and “fixed-point” instruction spellings that use FPR operands. Integration role is narrower than `loongson-2e.s`; risk is mostly opcode table coverage and ensuring these instructions remain gated to the correct extension.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f.s`
Purpose: base Loongson 2F opcode suite covering conditional moves, `.g` arithmetic, fused FP ops, and paired-single instructions, but not the separate MMI block. Study note: it complements `loongson-2f-mmi.s` and the workaround-specific files; risk is incomplete separation between base 2F and MMI feature flags.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-3a-2.s`
Purpose: exercises Loongson 3A GS load/store and compare instructions, including byte/half/word/dword variants, coprocessor forms, indexed forms, and quadword loads/stores. Important symbols are the many `gsl*`, `gss*`, `gslq/gssq`, and `*c1` mnemonics; risk is complex operand-format handling, especially indexed addressing and signed offset boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-3a-3.s`
Purpose: minimal hazard/encoding regression for `gslq` followed by a normal branch. Study note: it is intentionally tiny, so the integration role is probably to catch interaction bugs between GS quadword ops and nearby branch encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-3a-mmi.s`
Purpose: Loongson 3A MMI test using the same SIMD/fixed-point families seen in the 2F MMI file. Integration role is to verify 3A still accepts the MMI subset; risk is feature inheritance bugs between Loongson CPU generations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-3a.s`
Purpose: small base Loongson 3A integer-extension test covering `movnz` and the `gs*` multiply/divide/mod families. Important symbols are `gsmult`, `gsdiv`, `gsmod`, and 64-bit variants; risk is mainly opcode recognition and correct feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-cam.s`
Purpose: tests a tiny set of Loongson CAM-related instructions: `campi`, `campv`, `camwi`, `ramri`. Integration role is pure opcode-table coverage; risk is low except for operand-format validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-ext2.s`
Purpose: exercises Loongson EXT2 bit-count instructions `cto/ctz/dcto/dctz`. Important detail is that both 32-bit and 64-bit forms are present, making this a direct extension-gating and encoding test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui-1.s`
Purpose: negative test for early `lui` diagnostics with obviously invalid immediates and operand classes. Important cases are out-of-range constants, huge constants, and register-valued expressions like `$3`/`($3)`; risk is diagnostic timing and message specificity.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui-2.s`
Purpose: negative `lui` test for expressions that fail later in assembly, such as symbol differences and division. Integration role is specifically late-stage expression validation, complementing `lui-1.s`; risk is phase-order regressions in error reporting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui.s`
Purpose: positive `lui` test covering literals, local-label arithmetic, symbol differences, direct symbol references, forward/backward local labels, and `.eqv`-defined bounds. Important symbols are `foo/bar/baz/ext`, labels `0:`-`4:`, and `min/max`; risk is relocation choice for symbol-valued immediates and correct evaluation of local-label arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-1.s`
Purpose: warning test under `.set noreorder` and `.set nomacro`, mixing PIC pseudos (`.cpload`, `.cpsetup`, `.cprestore`, `.cpreturn`) and `la` in and out of branch delay slots. Important symbols are `early_global`, `late_global`, and `local`; risk is whether forbidden macro expansion is still attempted or only warned depending on symbol visibility timing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-2.s`
Purpose: simpler nomacro warning test for `la` against a later global and a local symbol, including delay-slot occurrences after `jr`. Study note: `late_global` is referenced before declaration while `local` is immediately available, so this isolates symbol-resolution timing effects.

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-3.s`
Purpose: nomacro warning test for `la` involving an early-defined “big” symbol and a later `.comm sdata,4` small-data symbol, again with delay-slot variants. Integration role is checking whether small-data optimizations trigger macro diagnostics consistently.

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-4.s`
Purpose: final nomacro warning case for a late-defined “big” symbol only. Study note: the file is intentionally minimal, so any warning differences should come from symbol timing and section-size heuristics rather than control flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mcu.s`
Purpose: MCU ASE regression covering `iret`, `aclr`, and `aset` with valid and invalid bit indices and offset ranges. Important configuration is `.set mcu`, `.ent/.end foo`, and `%lo(foo)` usage; risk is range checking around `2047/-2048`, full-width constants, and acceptance of symbolic offsets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-b16.s`
Purpose: long-distance branch-size test for microMIPS compact branches, with `.space 65536` forcing large separation before `b16`, `bnez16`, `beqz16`, and unsuffixed forms. Integration role is branch-range validation across 16-bit and generic spellings; risk is wrong relaxation or incorrect overflow handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-absolute-addend.s`
Purpose: absolute-target microMIPS branch test where the branch destination is `bar + 0x1234` and `bar` is an absolute `.set` symbol. Important configuration is `.set micromips` inside a normal function shell; risk is absolute-address branch rewriting and addend handling for compact branch forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-absolute.s`
Purpose: same as the addend file but with plain absolute symbol `bar`. Study note: this isolates absolute-branch handling from addend arithmetic, so differences should come only from offset addition logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-delay.s`
Purpose: large delay-slot regression for microMIPS branch-and-link variants (`bltzal`, `bltzals`, `bltzall`) using slot instructions that are themselves macros or immediate-sensitive encodings. Important configuration is `.set noreorder`; risk is fixed-size delay-slot legality, macro expansion in slots, and register/immediate combinations that may force unexpected 32-bit encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-relax.s`
Purpose: comprehensive branch/jump relaxation test over near and far targets (`test`, `test2`, `test3`) with many 16-bit and 32-bit branch spellings, conditional `insn32` paths, and large `.skip` gaps. Integration role is core relaxation coverage for microMIPS; risk is reach calculation, instruction-size selection, and preserving delay-slot semantics while relaxing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-ill.s`
Purpose: negative test for illegal microMIPS constructs, including malformed `lwm` register ranges and invalid `li.s` forms. Important cases are mixed GPR/FPR ranges, reversed ranges, floating overflow (`2.0e1000`), and missing operands; risk is parser permissiveness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-size-0.s`
Purpose: explicit-size-override testbed for `16`/`32` suffixed microMIPS forms across ALU ops, branches, delay slots, and shifts, plus deliberate error cases for mapped immediates and `addiusp16`. Important symbols are `bar` and the `noreorder` blocks; risk is size-forcing semantics overriding normal macro choices incorrectly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-size-1.s`
Purpose: reduced-size-override companion to `micromips-size-0.s`, omitting cases that are invalid or unavailable in this configuration and focusing on the accepted subset. Study note: this is useful as a “clean” size-selection baseline, while `-0` also probes expected failures.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay-1.s`
Purpose: tests warning/correct expansion behavior for fixed-size microMIPS branch delay slots when the slot instruction is `nop`, a large-constant macro branch (`bgt`), `jals`, or `balign`. Important config is `.set dspr2`, `.set noreorder`, `.set noat`; risk is the assembler accidentally expanding a slot instruction beyond the allowed size.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay.s`
Purpose: focused delay-slot test for `jalrs` with candidate slot instructions like `and`, `swr`, `swl`, `mul`, `sltu`, `add`, and `sub`. Integration role is ensuring fixed-size call-delay slots reject or warn on instructions that would require unsuitable encodings or macros.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips.s`
Purpose: omnibus microMIPS assembler regression file covering compact/noncompact instruction forms, pseudos, branches, CP0/CP1/CP2, loads/stores, paired-single FP, MIPS64R2 extensions, delay slots, and special-case spec instructions. Important configuration includes `.set micromips`, conditional `compact`/`insn32`, macro `DSNOP`, and later mode changes (`mips64r2`, `noreorder`); risk is extremely broad, but especially instruction-size selection, macro expansion, and relocation behavior across mixed ISA modes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips32-move.s`
Purpose: tests how `move` maps under `.set micromips` and `.set insn32`, with explicit comparison against `addu`, `daddu`, and `or`. Study note: the file is intentionally tiny so any difference is attributable to pseudo-op preference in 32-bit-only microMIPS mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips32-cp2.s`
Purpose: microMIPS MIPS32-derived coprocessor-2 regression covering `bc2*`, `cfc2`, `ctc2`, `mfc2`, `mtc2`, and raw `cop2` immediate encoding. Important detail is the explicit note that cp2 ranges differ in microMIPS and that no `sel` form is used; risk is opcode-space confusion with cp0/fpu forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips32-imm.s`
Purpose: checks the accepted immediate width for microMIPS `wait` and `sdbbp`, using `0x3c3` as a 10-bit value. Integration role is immediate-range validation specific to microMIPS encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips32r2-cp2.s`
Purpose: microMIPS MIPS32r2 coprocessor-2 test for `mfhc2` and `mthc2`. Study note: it isolates the high-half register forms that are only available in later ISA revisions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips@mips64-cp2.s`
Purpose: microMIPS MIPS64-derived coprocessor-2 test for `dmfc2` and `dmtc2`. Integration role is straightforward 64-bit cp2 opcode coverage with no `sel` field complications.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic.s`
Purpose: annotated ABI32 PIC macro-expansion test covering `cpload/cprestore/cpadd`, `la`, `j/jal`, `lw/ld/sw/sd`, unaligned helpers, `li.d`, `seq/sne`, and `move`. Important symbols are `shared` in `.sdata`, `unshared` in `.data`, and `end`; the inline comments define the expected expansion sequence, so risk centers on GP/GOT relocation choice and PIC call-sequence correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic2.s`
Purpose: focused PIC call/restore test for three `.cprestore` offsets (`8`, `32768`, `65536`) and the interaction between restore loads and `jalr $25`. Important configuration is explicit `nop` barriers under `.set noreorder`; risk is placing GP restore instructions into delay slots or mis-materializing large stack offsets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32.s`
Purpose: non-PIC ABI32 baseline for the same macro families as `mips-abi32-pic.s`, with comments documenting expected non-GOT expansions. Integration role is comparison against the PIC version; risk is mostly GP-relative small-data handling versus `lui/addiu` absolute sequences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-double-float-flag.s`
Purpose: tests `.set singlefloat` and `.set doublefloat` state changes, including push/pop restoration, while assembling both `add.s` and `add.d`. Study note: the file is about feature-flag state management rather than encoding diversity.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp32-pic.s`
Purpose: explicit `gp32/fp32` PIC variant of the ABI32 PIC macro test. Key behavior should match `mips-abi32-pic.s`; risk is only that explicit mode flags alter `li.d` or load/store macro selection differently from the generic ABI32 case.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp32.s`
Purpose: explicit `gp32/fp32` non-PIC counterpart to `mips-gp32-fp32-pic.s`. Integration role is confirming that explicit register-width mode does not change the non-PIC expansion pattern relative to `mips-abi32.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64-pic.s`
Purpose: PIC macro test under `gp32/fp64`, where the main visible difference is 64-bit FPU constant loading (`li.d $f0`) and the intentional `add.d` line that should warn under `-mfp32` assumptions. Risk is FPR-width-sensitive expansion, especially constant materialization via GOT vs immediate synthesis.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64.s`
Purpose: non-PIC `gp32/fp64` counterpart to the prior file. Important study point is that `li.d $f0` becomes GP-relative `ldc1` in the non-PIC layout; risk remains FP register-width-dependent pseudo behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp32-pic.s`
Purpose: PIC test under 64-bit GPRs but 32-bit FPR mode, adding real 64-bit address/data pseudos like `dla`, `uld`, `usd`, and large compare macros (`bgt`, `bleu`) that expand into multi-instruction sequences. Key symbols are still `shared/unshared/end`; risk is 64-bit GPR macro synthesis combined with 32-bit FP restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp32.s`
Purpose: non-PIC `gp64/fp32` counterpart to the previous file. Integration role is checking direct `hi/lo` addressing and unaligned 64-bit helpers without GOT mediation; risk is mostly 64-bit compare/address macro correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp64-pic.s`
Purpose: full 64-bit GPR/FPR PIC macro-expansion test, including 64-bit `li.d` to both GPR and FPR destinations plus 64-bit compare/address pseudos. Important difference from `gp64-fp32-pic` is true 64-bit FPR constant load via `dmtc1`/`ldc1`; risk is combined GP64/FP64 state affecting both relocations and register transfer sequences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp64.s`
Purpose: non-PIC `gp64/fp64` baseline. Study note: it is the cleanest fully-64-bit non-PIC macro reference in this subset, covering `dla/uld/usd` and 64-bit compare pseudos without PIC scaffolding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hard-float-flag.s`
Purpose: tests `.set softfloat` / `.set hardfloat` push-pop handling while still assembling floating-point instructions. Integration role is state-flag regression analogous to `mips-double-float-flag.s`; risk is only that flag restoration leaks across push/pop boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hi16-orphan-addend.s`
Purpose: checks `%hi/%lo`, `%dtprel_hi/%lo`, and `%tprel_hi/%lo` with nontrivial addends across normal MIPS and alternate ISA mode (`micromips` or `mips16`) functions. Important symbols are `fun1`-`fun4`, `var1`-`var3`; risk is hi/lo relocation pairing when the high part appears “orphaned” across mode changes or when addends require carry adjustment.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-match.s`
Purpose: realistic mixed-mode hi/lo matching regression using hand-written code that calls `func1`-`func4`, mixes `%hi/%lo` references, and switches into `mips16`/`micromips` for `pdelt`. Important symbols include `hilo_match`, `var2`, `var5`, `var6`, and weak locals in multiple sections; risk is relocation-pair matching surviving reordering, mode switches, and long function bodies.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-n64.s`
Purpose: exhaustive n64 address-synthesis test using `%highest/%higher/%hi/%lo` plus `dsll32` and `daddu` to build 64-bit addresses and then use them in loads. Important symbols are `data_label`, `data_label2`, external/common/local symbols, and a wide range of addends; risk is carry propagation between relocation pieces and correct handling of 64-bit sign/zero extension.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo.s`
Purpose: 32-bit counterpart to `mips-hilo-n64.s`, using `%hi/%lo` pairs for address formation and memory references over literals, symbols, and addends. Integration role is foundational relocation-pair testing for classic MIPS `lui/addiu` and `lui/lw` sequences; risk is `%hi` carry adjustment and symbol-size independence.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-jalx-2.s`
Purpose: tests `jalx` to a local label that is explicitly switched into `mips16` mode and aligned differently. Important configuration is `.set mips16` around label `1:` and `.align 1/2`; risk is incorrect ISA-mode bit handling when the target is local rather than external.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-jalx.s`
Purpose: minimal test that `jalx external_label` emits the cross-ISA call opcode. Integration role is pure encoding coverage; the trailing alignment just normalizes disassembly layout.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-macro-ill-nofp.s`
Purpose: negative test for FP-related macros when floating point is disabled, covering `ldc1/lwc1`, `l.d/l.s`, `li.d/li.s`, `sdc1/s.d`, and `trunc.w.*`. Important symbol is data label `d`; risk is accidental acceptance of FP pseudos when no FP unit/support is configured.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-macro-ill-sfp.s`
Purpose: narrower negative test for double-precision-related macros when only single-precision FP support exists. Integration role is separating “no FP at all” failures from “no double-precision” failures.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-tls-hilo-match.s`
Purpose: TLS-flavored hi/lo matching test for `%hi/%lo`, `%dtprel_hi/%lo`, and `%tprel_hi/%lo` with two different addends, across normal and `micromips`/`mips16` modes. Important symbols are `fun1`-`fun4`, `var1`-`var3`; risk is correct pairing and carry behavior for TLS relocations, which are more specialized than plain `%hi/%lo`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips1-fp.s`
Purpose: tiny acceptance check for MIPS I floating-point instructions, using just `add.s` and `mfc1`. Integration role is sanity coverage that FP support exists in the oldest ISA mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-32@mips16-asmacro.s`
Purpose: wrapper file that forces `.set mips32` and then includes `mips16-asmacro.s`. Dependency is explicit on the included source; integration role is verifying `asmacro` behavior when MIPS16 assembly macros are interpreted in a MIPS32-capable environment.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-64@mips16-asmacro.s`
Purpose: same wrapper pattern as the previous file, but with `.set mips64`. Study note: this isolates any ISA-width-dependent differences in `asmacro` expansion coming from the included file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-0.s`
Purpose: absolute-relocation test in MIPS16 mode using `li $16, 1f - .` followed by `addiu $4,$29,0x1234`. Important detail is that the expression is absolute, not symbolic PC-relative relocation; risk is incorrect treatment of `1f - .` as a branch-like offset.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-1.s`
Purpose: 64-bit/MIPS16 analogue of `absolute-reloc-0.s`, using `daddiu` instead of `addiu/li`. Integration role is confirming that absolute-expression handling is consistent for 64-bit immediate forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-2.s`
Purpose: broad MIPS16 absolute-expression test across many opcodes (`addiu`, `cmpi`, loads/stores, `li`, shifts, `slti*`). Important symbol is absolute `bar`; risk is inconsistent operand-class treatment for absolute values across compact MIPS16 instruction families.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-3.s`
Purpose: 64-bit extension of `absolute-reloc-2.s`, covering `daddiu`, `dsll/dsra/dsrl`, `ld/lwu/sd`, etc. Study note: this isolates which MIPS16e64 forms accept absolute expressions and how they encode them.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-asmacro.s`
Purpose: direct test of the `asmacro` pseudo with varied six-argument patterns under `.set mips16`. Integration role is parser/expander coverage; the argument combinations appear chosen to hit edge register/immediate encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-1.s`
Purpose: MIPS16 absolute-branch test where `bar` is a predefined absolute symbol (`0x1235`). Important instructions are `b`, `bteqz`, `btnez`, `beqz`, and `bnez`; risk is absolute-target branch encoding rather than symbol relocation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-2.s`
Purpose: same branch forms as the previous file, but using the numeric literal `0x1235` directly instead of `.set bar`. Study note: this separates absolute-expression parsing from absolute-symbol handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-addend-1.s`
Purpose: MIPS16 absolute-branch test with addends, using `bar + 0x1234` where `bar` is defined up front as absolute `0x12345679`. Risk is absolute addend folding on branch targets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-addend.s`
Purpose: same absolute-branch-with-addend test as the prior file, but with `.set bar` placed after the function. Integration role is checking whether absolute symbol definition order affects assembly-time resolution.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute.s`
Purpose: same as `branch-absolute-1.s` but with `.set bar` after the function body. Study note: this is the no-addend counterpart to the delayed-definition case.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-0.s`
Purpose: relocatable MIPS16 branch-with-addend test where `foo` appears before local target `bar`. Important role is relocation generation rather than absolute folding; risk is branch addend encoding against a later local label.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-1.s`
Purpose: same relocatable branch-with-addend test, but `bar` is defined before `foo`. This isolates whether target-definition order changes relocation/emission behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-2.s`
Purpose: relocatable branch-with-addend test where `bar` is global and separated by extra space after its definition. Risk is external visibility affecting relocation kind or branch extension policy.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-3.s`
Purpose: unresolved-symbol branch-with-addend test, since `bar` is never defined in the visible file. Integration role is ensuring the assembler still emits the right relocation for external resolution.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-4.s`
Purpose: range-edge test for MIPS16 branch addends using `bar + 4 ± (0x7fff/0x8000 << 1)`, which sits on the legal displacement boundaries. Study note: this is specifically about upper/lower accepted limits for the branch addend after PC biasing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-5.s`
Purpose: out-of-range companion to `branch-addend-4.s`, using `0x8000<<1` and `0x8001<<1` to cross the expected legal bounds. Risk is silent truncation versus proper overflow diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-0.s`
Purpose: relocatable MIPS16 branch test without addends, with `foo` before local `bar`. Integration role is the simplest symbol-branch relocation case for the five compact branch mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-1.s`
Purpose: same branch-relocation test, but with `bar` defined before `foo`. Study note: it complements `-0` by removing forward-reference effects.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-2.s`
Purpose: same as the prior reloc tests, but `bar` is global. Risk is whether symbol binding changes relocation form or assembler extension behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-3.s`
Purpose: unresolved-symbol branch-relocation case for the five MIPS16 branch mnemonics. Integration role is external relocation emission only.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-4.s`
Purpose: branch-relocation test with `foo` and `bar` placed in separate named text sections, `foo` first. Risk is cross-section branch relocation handling and section-relative distance assumptions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-reloc-5.s`
Purpose: same separate-section reloc test as `-4`, but with `.text.bar` emitted before `.text.foo`. Study note: this isolates section-order effects on emitted relocations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-unextended-1.s`
Purpose: tests `.set noautoextend` behavior for plain MIPS16 branches without explicit `.t` suffixes. Important symbols are `foo` and unresolved `baz`; risk is the assembler auto-extending when it should preserve the unextended form or reject it.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-unextended-2.s`
Purpose: tests `.set autoextend` combined with explicit `.t` suffixes (`beqz.t`, `b.t`, etc.), forcing the unextended encodings even when autoextension is enabled. Integration role is suffix precedence over global extension policy.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-dwarf2.s`
Purpose: MIPS16 DWARF2 test mixing `.loc`-annotated instructions, large alignment/padding, and hand-written `.debug_info`, `.debug_abbrev`, and `.debug_line` sections. Important symbols are `.Ltext0/.Letext0` and the manual debug labels; risk is address-size or line-table mismatches for compact MIPS16 code.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-e.s`
Purpose: relocation/disassembly test involving local labels `l1`, numeric label `1b`, and `.word` references with addends placed into a custom section. Important detail is the references to `g1`/`g1+8`, which are unresolved in the visible file; risk is preserving correct address bits and addends for MIPS16 code labels.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend-swap.s`
Purpose: tests how an `extend 0x123` prefix interacts with subsequent control-transfer instructions (`jal`, `jalx`, `jr`, `jalr`) under MIPS16/MIPS1. Integration role is ensuring any instruction swapping or special-case branch encoding does not detach the `extend` from the intended consumer.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend.s`
Purpose: direct test of `extend` immediate values from `0` through `0x7ff`, each followed by the same `addiu $16,$29,0`. Important config is `.set noreorder`; risk is range checking and correct attachment of each extension word to the following instruction.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-f.s`
Purpose: tiny relocation test with `.word l1+3` stored in a custom section, likely checking low-bit/addend handling for a MIPS16 code label. Integration role is minimal but useful for address-tag or odd-offset edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-hilo.s`
Purpose: MIPS16 counterpart to the classic hi/lo tests, synthesizing addresses via `li %hi`, `sll 16`, and `addiu %lo`, then using them in loads. Important symbols mirror `mips-hilo.s`; risk is MIPS16 macro expansion for large constants and preserving correct `%hi/%lo` carry behavior in compact instruction sequences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-e.s`
Purpose: exhaustive suffix-`.e` instruction-form test for MIPS16, covering address-generation, branches, loads/stores, arithmetic, jumps, save/restore, conversion, mult/div, and 64-bit forms. Important feature is that each mnemonic is mapped to a conceptual encoding class via comments; risk is parser acceptance and correct selection of the “extended” form for a very large surface area.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-length-bad.s`
Purpose: negative parser test for malformed MIPS16 instruction-length suffixes like `break.`, `exit.ex`, `nop.ty`, `li.ez`. Integration role is lexical/suffix validation rather than encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-length-noargs.s`
Purpose: parser test for no-argument `.t` forms (`entry.t`, `exit.t`, `nop.t`), including comments to ensure tokenization is stable. Risk is very small but specific to suffix parsing on zero-operand mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-t.s`
Purpose: exhaustive suffix-`.t` companion to `mips16-insn-e.s`, using the same instruction families but forcing the alternate compact-length form. Integration role is side-by-side coverage that `.t` and `.e` parsing/selection remain distinct; risk is the assembler treating the suffixes as synonyms or ignoring one of them.
