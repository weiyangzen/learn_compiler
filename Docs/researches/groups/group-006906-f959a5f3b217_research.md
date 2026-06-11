## `sources/llvm-project/llvm/test/MC/ARM/error-location.s`
Purpose: regression test for `llvm-mc` ARM/Thumb diagnostics, especially that errors point at the right source line/column when expressions, fixups, and relocations fail. Important symbols are `undef`, `x_a`, `y_a`, `label1`, and section splits `sec_x`/`sec_y`; dependencies are `llvm-mc` plus `FileCheck` regexes that accept either ARM or Thumb wording. Integration role is MC-layer validation of expression parsing and relocation legality; key risk is brittleness because comment order is intentionally curated to force deterministic diagnostic ordering.

## `sources/llvm-project/llvm/test/MC/ARM/fconst.s`
Purpose: checks ARM alias parsing from `fconsts`/`fconstd` into canonical `vmov.f32`/`vmov.f64` immediates, including conditional forms. Important configuration is `-mcpu=cortex-a8 -triple armv7-apple-darwin -show-encoding`; visible symbols are the aliased mnemonics and expected encodings. Integration role is assembler alias lowering plus immediate decoding; study note: this file documents the 8-bit FP immediate mapping by example rather than by tables.

## `sources/llvm-project/llvm/test/MC/ARM/fdpic.s`
Purpose: validates FDPIC-only relocations, ELF header tagging, and TLS FDPIC relocation kinds. Important configuration is `--fdpic` versus normal object mode; symbols `f`, `tls0`, `tls1`, `tls2` exercise `FUNCDESC`, `GOTFUNCDESC`, `GOTOFFFUNCDESC`, `tlsgd_fdpic`, `tlsldm_fdpic`, `gottpoff_fdpic`. Integration role is MC-to-ELF relocation emission and mode gating; main risk is ABI drift because this couples parser syntax, relocation numbering, and readelf formatting.

## `sources/llvm-project/llvm/test/MC/ARM/fixup-cpu-mode.s`
Purpose: regression for PR18303 ensuring a branch fixup created in Thumb code remains Thumb-wide (`b.w`) even after a later `.code 32` switch. Important symbols are `.code 16`, `.code 32`, global `edata`, and the single `b edata`. Integration role is fragment/fixup mode preservation across later assembler state changes; risk is subtle dependence on how fixups capture ISA state.

## `sources/llvm-project/llvm/test/MC/ARM/fixup-pcrel9.s`
Purpose: checks endian-sensitive encoding of a `vldr.16` PC-relative 9-bit fixup. Important configuration is big-endian `armebv8.2a-eabi` vs little-endian `armv8.2a-eabi`, with `.fpu crypto-neon-fp-armv8` and `.arch_extension fp16`; local constant `.LCPI0_0` supplies the literal. Integration role is backend byte layout for FP16 literal loads; study note: the test isolates section bytes rather than mnemonic text to catch endianness regressions.

## `sources/llvm-project/llvm/test/MC/ARM/fixup-per-fragment.s`
Purpose: ensures relaxation uses the fragment’s subtarget, not the file-global/default subtarget. Important directives are `.thumb`, later `.arch armv4t`, and two `ldr r0,=...` pseudo-ops separated by `.space 1024`; the first may relax to `ldr.w`, the second must not. Integration role is literal-pool relaxation under changing architecture features; risk is fragment-local feature tracking bugs yielding wrong instruction selection or missed range errors.

## `sources/llvm-project/llvm/test/MC/ARM/fp-armv8-m.s`
Purpose: large positive coverage for ARMv8.1-M FP/MVE scalar FP opcodes, especially ARMv8 FP extensions reused in M-profile. Important configuration is `thumbv8.1m.main` with either `+mve.fp,+fp64` or `+fp-armv8,+fp64`; symbols are instruction families `vcvt{b,t}`, `vcvt{a,n,p,m}`, `vsel*`, `vmaxnm`/`vminnm`, `vrint*`, and `vmrs ... mvfr2`. Integration role is encoding validation and predicate handling under IT blocks; risk is sheer breadth, since failures can come from parser acceptance, feature gating, or encoding bits.

## `sources/llvm-project/llvm/test/MC/ARM/fp-armv8.s`
Purpose: ARM-state counterpart to the previous file, checking ARMv8 FP ARM-mode encodings and conditional forms. Important configuration is `-triple armv8 -mattr=+fp-armv8 -show-encoding`; instruction families mirror the M-profile file but with ARM byte order and different legal operand examples such as high `d` registers. Integration role is ARM-mode encoding coverage for ARMv8 FP extensions; study note: comparing this with `fp-armv8-m.s` shows how identical semantics serialize differently across ISAs.

## `sources/llvm-project/llvm/test/MC/ARM/fp-const-errors.s`
Purpose: negative tests for floating-point immediate parsing and alias misuse. Important symbols are invalid `vmov.f32/f64` constants, misuse of hex-encoded immediates with `vmov.f*`, misuse of decimal FP immediates with `fconsts/fconstd`, and `vmov.i64` with a too-large literal. Integration role is parser/operand-class validation; risk is that diagnostics may change wording if immediate-decoding logic is refactored.

## `sources/llvm-project/llvm/test/MC/ARM/full_line_comment.s`
Purpose: verifies that full-line `#` comments are ignored in ARM assembly, even with leading whitespace. Important directives are `.data`, `.long 0`, and a commented-out `.long 1`; dependency is plain `llvm-mc` textual output. Integration role is lexer/comment handling, especially Darwin-style/comment compatibility; low risk, but easy to regress when tokenization changes.

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neg.s`
Purpose: comprehensive negative coverage for scalar FullFP16 instructions when `-fullfp16` or related register support is absent. Important configuration is `armv8a-none-eabi` with `-mattr=-fullfp16` in ARM and Thumb; symbols cover arithmetic, comparison, conversions, rounding, fused ops, FP16 loads/stores/moves. Integration role is feature gating for scalar FP16 plus separate gating for “16-bit fp registers”; risk is diagnostic overlap because some failures are feature-based and some are register-class-based.

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon-neg.s`
Purpose: negative coverage for NEON FullFP16 instructions when either `fullfp16` or `neon` is missing. Important configuration toggles `+/-fullfp16` and `+/-neon` in both ARM and Thumb; visible instruction families include vector arithmetic, comparisons, conversions, reciprocal/rsqrt helpers, and rounding. Integration role is combined feature checking for vector FP16; study note: the `{{full half-float|NEON}}` regex intentionally tolerates either failing prerequisite first.

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon.s`
Purpose: positive encoding coverage for NEON/vector FullFP16 in ARM and Thumb. Important configuration is `armv8a-none-eabi` or `thumbv8a-none-eabi` with `+fullfp16,+neon`; symbols span arithmetic, lane ops, compares, reciprocal helpers, integer conversions, and `vrint*`. Integration role is vector FP16 encoding validation across both ISAs; risk is width/endianness confusion because many instructions differ only in a few opcode bits.

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-nopred.s`
Purpose: checks that many scalar FullFP16 instructions are not ARM-predicable even when the feature exists. Important configuration is `+fullfp16` in ARM and Thumb with implicit IT enabled for Thumb; symbols append condition codes to arithmetic, comparisons, loads/stores, and moves, all expected to fail with “instruction is not predicable”. Integration role is predicability metadata validation; risk is that adding implicit IT support to a mnemonic accidentally masks a non-predicable instruction class.

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16.s`
Purpose: primary positive coverage for scalar FullFP16 instruction encodings in ARM, Thumb2, and Thumb v8.1-M forms. Important configuration is `+fullfp16` across several triples; instruction families include scalar arithmetic, conversions, `vsel*`, `vmaxnm`/`vminnm`, rounding, fused ops, `vmovx`/`vins`, FP16 loads/stores, and register moves. Integration role is the main acceptance/encoding matrix for scalar FP16; study note: the duplicate spellings `vrint*.f16` and `vrint*.f16.f16` intentionally prove alias normalization.

## `sources/llvm-project/llvm/test/MC/ARM/gas-compl-copr-reg.s`
Purpose: GNU-compatibility test that `crN` parses as coprocessor register `cN` in `ldc`/`stc`. Important symbols are `p12/cr4` and `p14/cr6` with exact encodings repeated twice. Integration role is syntax compatibility with GAS front-end expectations; low risk, but valuable for parser alias stability.

## `sources/llvm-project/llvm/test/MC/ARM/gas-compl-mem-offset-paren.s`
Purpose: GNU-compatibility coverage for parenthesized and `$`-prefixed memory offsets in load syntax. Important examples are `[sp, (15)]`, `#(15)`, `$(15)`, and nested arithmetic like `(((15+5)*5))`. Integration role is expression parsing in memory operands; risk is over-acceptance versus strict ARM syntax, but the file documents intentional GAS compatibility.

## `sources/llvm-project/llvm/test/MC/ARM/hilo-16bit-relocations.s`
Purpose: checks Darwin textual preservation of `:lower16:` / `:upper16:` expressions involving a symbol difference from a label plus addend. Important symbols are `_t`, `L1`, and `L_foo$non_lazy_ptr`; configuration targets `armv7-apple-darwin`. Integration role is Mach-O relocatable expression formatting and movw/movt lowering; study note: the test is about printed assembly form, not object relocations.

## `sources/llvm-project/llvm/test/MC/ARM/idiv-2op.s`
Purpose: validates two-operand aliases for `sdiv`/`udiv`, which should expand to `dst=lhs`. Important configuration spans Cortex-M3, Cortex-A15, ARMv8, ARM vs Thumb, and toggled `hwdiv` subfeatures; symbols are `sdiv r1, r2` and `udiv r3, r4`. Integration role is parser aliasing plus feature-conditioned encoding choice; risk is subtle because ARM and Thumb divide features are independently gated.

## `sources/llvm-project/llvm/test/MC/ARM/idiv.s`
Purpose: positive coverage for canonical three-operand `sdiv`/`udiv` encodings across CPUs and feature flags. Important configuration mirrors `idiv-2op.s`; symbols are `sdiv r1, r2, r3` and `udiv r3, r4, r5`. Integration role is baseline hardware-divide acceptance and encoding; this file complements the alias-focused two-operand version.

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation-v8.s`
Purpose: verifies implicit IT generation for ARMv8.1-M PAC/BTI-style instructions. Important configuration is `thumbv8.1m.main-arm-none-eabi -arm-implicit-it=always -mattr=+pacbti`; symbols `autgeq`, `pacgeq`, `bxauteq` must be grouped under `ittt eq`. Integration role is Thumb implicit-IT formation for newer instruction classes; risk is feature-specific predicability metadata.

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation.s`
Purpose: extensive behavioral spec for automatic IT block synthesis in Thumb when `-arm-implicit-it=always` is enabled. Important symbols are many sections `test1`..`test99` covering block sizing, opposite conditions, labels, section/ISA/CPU/FPU flushes, explicit `it`, branch-like termination, 16-bit ALU flag-setting interactions, directives, `.rept`, and EOF flush. Integration role is high-level state machine validation for implicit IT tracking; main risk is brittleness because many unrelated parser/encoder changes can alter exact emitted instruction forms.

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it.s`
Purpose: tests explicit vs implicit IT policy modes (`never`, `always`, `arm`, `thumb`) and the different Thumb error/ARM warning behavior. Important sections `test1`..`test5` cover lone predicated ops, correct/incorrect explicit IT blocks, and condition inversion rules. Integration role is policy enforcement at parse/diagnostic time; study note: this file documents the cross-mode semantic split clearly.

## `sources/llvm-project/llvm/test/MC/ARM/inst-arm-suffixes.s`
Purpose: negative test that `.inst.n` and `.inst.w` width suffixes are illegal in ARM mode. Important configuration is `.syntax unified`, `.arm`, and invalid directives inside function `suffixes_invalid_in_arm`. Integration role is directive validation by current ISA state; low complexity, but prevents ambiguous raw-instruction emission.

## `sources/llvm-project/llvm/test/MC/ARM/inst-constant-required.s`
Purpose: verifies `.inst` requires a constant expression, not a label/symbol reference. Important symbols are `.Label`, `movs r0, r0`, and `.inst .Label`. Integration role is raw instruction directive operand checking; risk is accidental relaxation into relocatable data, which this test forbids.

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-emit.s`
Purpose: ensures `.inst.w` prints back as separate `inst.w` directives in assembly output for Thumb functions. Important symbols are `emit_asm` and `.inst.w 0xf2400000, 0xf2c00000`; configuration uses assembly output, not object bytes. Integration role is asm-printer round-tripping for raw instruction directives; study note: it preserves instruction granularity instead of collapsing into `.short`/`.word`.

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-it-vpt.s`
Purpose: checks that raw `.inst.n/.inst.w` inside IT or VPT context do not corrupt following instruction parsing/printing. Important symbols are `it eq`, `vpst`, `ite eq`, raw encodings for `addeq` and `vaddt.i32`, and subsequent real instructions. Integration role is context tracking around opaque raw instruction emission; risk is stale predicate state leaking across `.inst`.

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-other.s`
Purpose: distinguishes how `.short`, `.inst.n`, and `.inst.w` are treated as code vs data across Mach-O/COFF/ELF object formats. Important symbols are `_func`, `bx lr`, `mov.w r0,#42`, and parallel checks against printed assembly and disassembly. Integration role is object-emission semantics for raw instruction directives; key risk is target-format divergence, which this file intentionally captures.

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive.s`
Purpose: checks raw section bytes emitted by `.inst`, `.inst.n`, and `.inst.w` under ARM/Thumb and little-/big-endian targets. Important sections are `.inst.arm_inst`, `.inst.thumb_inst_n`, `.inst.thumb_inst_w`, and `.inst.thumb_inst_inst`; configuration uses `llvm-readobj -S --sd`. Integration role is endian-correct binary layout for instruction directives; study note: `.inst.w` with multiple operands emits concatenated words in source order.

## `sources/llvm-project/llvm/test/MC/ARM/inst-overflow.s`
Purpose: negative test that `.inst` rejects a 32-bit overflow (`1 << 32`) in ARM mode. Important symbols are function `constant_overflow` and the single overflowing directive. Integration role is constant-range checking for raw ARM instruction emission; simple but ABI-relevant because overflow would silently truncate bits.

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow-2.s`
Purpose: negative test that `.inst.w` rejects values too large for 32-bit Thumb raw emission. Important symbol is `.inst.w 1 << 32`. Integration role is range enforcement specific to wide Thumb raw instructions.

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-overflow.s`
Purpose: negative test that `.inst.n` rejects a value too large for 16-bit Thumb and suggests `.inst.w` instead. Important symbol is `.inst.n 1 << 31`. Integration role is user guidance plus narrow-width range enforcement.

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes-auto.s`
Purpose: verifies plain `.inst` in Thumb assembly auto-selects `.inst.n` or `.inst.w` based on operand size. Important example is `.inst 0x4770, 0xf04f002a` expected to print as one narrow and one wide directive. Integration role is convenience parsing/printing for Thumb raw instruction data; risk is ambiguity resolution regressions.

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes.s`
Purpose: negative test that ambiguous `.inst` in Thumb mode without width suffix is rejected. Important symbol is `.inst 0xff00`, which could plausibly be narrow or part of a wide encoding. Integration role is preventing silent mis-sizing of Thumb raw instructions.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-addsub.s`
Purpose: exercises rich multi-note diagnostics for invalid `add`/`sub` forms involving `sp` in Thumb iOS assembly. Important symbols are invalid `add`, `addw`, `sub`, `subw` variants using bad source/destination register combinations or shifts; dependencies are exact diagnostic note sequencing from `llvm-mc`. Integration role is matcher error quality, not just rejection; risk is brittleness because multiple candidate instruction classes contribute notes.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-armv8r.s`
Purpose: verifies `smc` remains unavailable without TrustZone on `armv8r` Cortex-R52/R52+. Important configuration is `-mcpu=cortex-r52` and `cortex-r52plus`; single symbol is `smc #0xf`. Integration role is architecture/extension gating for secure monitor instructions.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-barrier.s`
Purpose: negative parser tests for `dmb`, `dsb`, and `isb` operand forms. Important symbols are out-of-range immediates, invalid barrier names, bracketed operands, junk token lists, commas-only, and float literals; checks assert distinct diagnostics like “expected an immediate or barrier type”. Integration role is operand parser robustness for barrier instructions; study note: this file is primarily about error classification, not semantics.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-crc32.s`
Purpose: checks CRC32 instructions are non-predicable even on ARMv8. Important symbols are condition-suffixed `crc32*` variants such as `crc32cbeq` and `crc32wle`. Integration role is predicability metadata for ARMv8 CRC extensions; low-risk but important for parser correctness.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-fp-armv8.s`
Purpose: negative coverage for ARMv8 FP instructions under missing `neon` or wrong operand/register classes. Important symbols include invalid `vsel*`, `vmaxnm*`, `vcvt*`, `vrint*`, and predicated forms that should be rejected; configuration is `-triple armv8 -mattr=-neon`. Integration role is feature gating and operand validation for ARMv8 FP extensions; risk is many overlapping failure modes, so wording changes can be fragile.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-hint-arm.s`
Purpose: checks ARM-mode `hint` immediate upper bound `[0,239]`. Important symbols are `hint #240` and `hint #1000`. Integration role is immediate-range validation for architectural hints.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-hint-thumb.s`
Purpose: Thumb-mode counterpart to the ARM hint test, showing multiple matcher candidates produce multiple notes. Important symbols are the same two invalid `hint` immediates; note the FIXME about operand subclassing. Integration role is matcher behavior in Thumb, highlighting current diagnostic duplication risk.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-idiv.s`
Purpose: negative coverage for divide instructions when the relevant ARM or Thumb divide feature is absent. Important configuration spans Cortex-A15 with feature suppression and generic armv7/thumbv7; symbols are `sdiv` and `udiv`. Integration role is subtarget feature gating and candidate-note emission; study note: separate “divide in ARM” and “divide in THUMB” requirements are intentionally exposed.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-instructions-spellcheck.s`
Purpose: exercises mnemonic spell-check suggestions for invalid instructions. Important symbols include omitted mnemonic, distant nonsense, close misspellings like `pushh`, `adXd`, `ad`, `ldre`, and `fadd`; checks differ for ARM and Thumb depending on supported candidate sets. Integration role is front-end UX for invalid mnemonic recovery; risk is fragile candidate ordering if the instruction table changes.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-neon-v8.s`
Purpose: negative tests for ARMv8 NEON/crypto-style instructions under missing FPARMv8 or invalid operand classes, including non-predicable forms. Important symbols cover `vmaxnm`, `vcvt*`, `vrint*`, AES/SHA ops, `vmull.p64`, and VFP-vs-NEON predication mismatches. Integration role is NEON parser, feature gating, and operand diagnostics; study note: several errors intentionally distinguish “invalid instruction” from “operand must be ...” to verify matcher specificity.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-special-reg.s`
Purpose: rejects invalid special register names/fields in `msr`. Important symbols are `apsr_c`, `cpsr_w`, `cpsr_cc`, and `xpsr_c`, all with `r0` sources. Integration role is special-register name parsing and architectural legality checks.

## `sources/llvm-project/llvm/test/MC/ARM/invalid-vector-index.s`
Purpose: checks malformed syntax near `ldrd` produces the specific “immediate value expected for vector index” diagnostic. Important symbol is the broken line `ldrd r6, r7 [r2, #15]`. Integration role is parser error recovery around missing comma/bracket tokens; low-level but useful for diagnostic stability.

## `sources/llvm-project/llvm/test/MC/ARM/it-nv.s`
Purpose: validates legal vs unpredictable IT predicate sequences involving `al`. Important symbols are invalid `ite/itee/itet/itte/ittte al` and valid `it/itt/ittt/itttt al`, plus a normal `ite eq` example. Integration role is IT mask/predicate legality checking; risk is parser acceptance of architecturally unpredictable sequences.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond-darwin.s`
Purpose: Darwin-specific test that `ldr =imm` pseudo-op preserves condition codes and can optimize to conditional `mov`/`movw`. Important symbols are sections `__TEXT,a/b/d`, labels `f0`..`f2`, IT blocks, and emitted temporary labels `Ltmp*`. Integration role is conditional pseudo-instruction lowering plus Mach-O constant-pool formatting; study note: compare with the ELF twin for syntax differences only.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond.s`
Purpose: ELF counterpart to the Darwin conditional `ldr` pseudo test. Important sections `a`, `b`, `c` and labels `f0`..`f2` exercise conditional constant-pool loads and `mov`/`movw` rewrites with `.Ltmp` locals. Integration role is pseudo lowering under condition codes for ELF syntax and section handling.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-darwin.s`
Purpose: large Darwin-focused coverage for `ldr =expr/symbol` lowering to constant pools or immediate moves, plus section-merging and macro cases. Important symbols are functions `f3`..`f17`, many `Ltmp*` pools, symbol references `foo/bar/baz/f5/f12`, `.equ expr`, and multiple target variants (`armv5`, `armv7`, `thumbv5`, `thumbv7`, `thumbv8m.base`). Integration role is one of the core pseudo-instruction tests for Mach-O; risk is broad surface area spanning immediate materialization heuristics, section-local pool management, and target feature differences.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-obj-errors.s`
Purpose: object-layout negative test for `ldr =...` when the eventual constant pool is out of PC-relative range. Important symbols are label `foo`, a single `ldr r0, =0x12345678`, and `.space 8000`; the error arises only at object writing, not parse time. Integration role is late fixup/range validation for pseudo-generated literal loads.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-parse-errors.s`
Purpose: parse-time negative test proving `mov r0, =0x101` is not a valid pseudo form. Important symbols are `.text`, label `bar`, and the bad token `=` after `mov`. Integration role is front-end syntax rejection, separate from object-layout errors.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-unpredictable.s`
Purpose: ensures `ldr =imm` does not optimize to unpredictable `mov` forms when destination is `pc` or `sp`. Important symbols are `ldr pc, =0x4` and `ldr sp, =0x8` across ARM, Thumb2, and Thumb1/Darwin variants. Integration role is safe pseudo lowering that respects architectural unpredictability; risk is over-aggressive move optimization.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-wide.s`
Purpose: tests `ldr.w =...` pseudo syntax: ignored in ARM, preserved in Thumb2, rejected in pre-Thumb2. Important symbols are functions `f1`..`f3`, constant and symbol loads, and pooled `.Ltmp` / `Ltmp` values. Integration role is width suffix handling on pseudo-instructions; study note: it separates pseudo width semantics from ordinary instruction width semantics.

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo.s`
Purpose: ELF twin of the large Darwin `ldr` pseudo test, covering constant pools, symbol loads, macro use, expressions, and move/materialization heuristics across ARM/Thumb targets. Important symbols mirror the Darwin file (`f3`..`f17`, `foo/bar/baz`, `.equ expr`, `.Ltmp*`). Integration role is core pseudo-instruction lowering for ELF; risk is high because many MC layers interact: parser, constant-pool manager, target immediate encoders, and section emission.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-imm.s`
Purpose: rejects GNU `ldrd/strd` alias forms with invalid immediate range in ARM mode and notes Thumb2-only alternatives. Important symbols are `ldrd r0, [r0, #512]` and `strd r0, [r0, #512]`. Integration role is alias parser diagnostics and mode-aware candidate reporting.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-regs.s`
Purpose: negative ARM-mode coverage for invalid GNU `ldrd/strd` register choices such as `r12` or odd `r1` as the implicit first register. Important symbols are the four invalid instructions under `.arm`. Integration role is alias expansion legality for ARM doubleword loads/stores.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm.s`
Purpose: positive ARM-mode coverage for GNU `ldrd/strd` aliases that infer the second register. Important symbols are writeback, post-indexed, and offset forms using base `r10` and implicit pair `r0,r1`. Integration role is alias lowering to canonical ARM encodings; study note: it explicitly asserts no unexpected `.code 16` leakage.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-bad-inst.s`
Purpose: generic negative test for too-few-operands and wrong register classes on `ldrd/strd` in both Thumb and ARM. Important symbols are empty `strd/ldrd`, single-operand versions, and invalid `s0` operands. Integration role is baseline matcher rejection for these mnemonics.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-sp.s`
Purpose: regression for architecture-version-specific GNU alias legality when the implicit second register becomes `sp`. Important configuration compares `armv7a` vs `armv8a` in both ARM and Thumb; symbols are `ldrd r12, [r0, #32]` and `strd r12, [r0, #32]`. Integration role is version-aware alias expansion and register-pair rules.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb-bad-regs.s`
Purpose: negative Thumb-mode coverage for invalid GNU alias register selections using `r12`. Important symbols are `ldrd r12, [r0, #512]` and `strd r12, [r0, #512]`. Integration role is Thumb alias legality, complementary to ARM bad-reg tests.

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb.s`
Purpose: positive Thumb-mode coverage for GNU `ldrd/strd` aliases, including the Thumb-only allowance for odd `Rt`. Important symbols are writeback/post-index/offset forms using `r10`, plus `r1,r2` pair cases. Integration role is Thumb alias lowering and encoding; study note: this contrasts with ARM rules where odd `Rt` is not allowed.

## `sources/llvm-project/llvm/test/MC/ARM/lit.local.cfg`
Purpose: lit configuration gate that marks the whole ARM MC test directory unsupported unless `ARM` is in `config.root.targets`. Important symbol is the single Python condition mutating `config.unsupported`. Integration role is test-suite portability and target filtering; low risk, but it defines the prerequisite for every file in this subset.

## `sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8-thumb.s`
Purpose: positive Thumbv8 acquire/release load-store instruction coverage plus negative gating on Thumbv7. Important symbols are `ldaex*`, `stlex*`, GNU alias forms for `*d`, and plain `lda/ldab/ldah/stl/stlb/stlh`; configuration compares `thumbv8` to `thumbv7`. Integration role is parser/encoder support for ARMv8 atomic acquire-release instructions in Thumb.

## `sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8.s`
Purpose: ARM-state counterpart for acquire/release instruction coverage, including sequential-register validation for doubleword forms. Important symbols are `ldaexd r2, r4, [r8]` and `stlexd r6, r2, r4, [r8]` negative cases, plus GNU alias shorthands. Integration role is ARM encoding and operand validation for v8 atomics; risk is pair-register sequencing logic.

## `sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors-2.s`
Purpose: object-output-stage diagnostics for relocations that should have used `:lower16:`-style modifiers but were accepted initially. Important symbols are `adds r0, r0, #foo`, `add r9, r0, #foo`, and invalid `movs r11, :upper8_15:#foo`. Integration role is late relocation availability checking; study note: this file complements the earlier parse-time error tests.

## `sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors.s`
Purpose: parse-time diagnostics for immediate expressions requiring split relocation syntax like `:lower16:` or Thumb byte-field variants. Important symbols are `movs/adds` with `#foo`, `movw/movt #foo`, wide `adds`/`add` cases, and invalid modifier combinations like `:lower16:` on `movs`. Integration role is operand parser guidance for relocatable immediates; risk is architecture-dependent acceptance between Thumb1 and Thumb2.

## `sources/llvm-project/llvm/test/MC/ARM/lsl-zero-errors.s`
Purpose: negative tests around the rule that `lsl #0` aliases `mov`, so register legality should match `mov`. Important symbols use `pc` and `sp` across `lsl`, `lsls`, `mov ..., lsl #0`, and `movs ..., lsl #0`; configuration compares Thumbv7, Thumbv8, and ARMv7. Integration role is alias-aware validation and diagnostic quality; study note: the file documents several known inconsistencies via `FIXME`.

## `sources/llvm-project/llvm/test/MC/ARM/lsl-zero.s`
Purpose: positive coverage that `lsl #0` and `mov ..., lsl #0` encode as `mov`, including correct 32-bit encodings inside IT blocks. Important symbols are `lsl sp,r0,#0`, `lsl r0,sp,#0`, and conditional `lsleq/lslseq/moveq/movseq`. Integration role is alias selection plus IT-block-sensitive width choice in Thumb.

## `sources/llvm-project/llvm/test/MC/ARM/ltorg-darwin.s`
Purpose: Darwin-specific validation of `.ltorg` dumping and clearing constant pools, including symbol literals and end-of-section pool emission. Important symbols are sections `__TEXT,a`..`__TEXT,f`, labels `f2`..`f13`, `Ltmp*`, and `.data_region/.end_data_region`. Integration role is Mach-O literal pool management; risk is section bookkeeping, especially after prior explicit `.ltorg` use.

## `sources/llvm-project/llvm/test/MC/ARM/ltorg-range.s`
Purpose: checks `.ltorg` placement preserves in-range literal loads across repeated pool dumps and long `.rep` gaps. Important symbols are repeated `ldr r0, =0x01020304`, two explicit `.ltorg`s, and `.rep 1028` word padding. Integration role is range-sensitive literal pool scheduling; study note: this uses disassembly to prove both code and literal presence.

## `sources/llvm-project/llvm/test/MC/ARM/ltorg.s`
Purpose: ELF twin of the Darwin `.ltorg` test, covering current-location dump, pool reset, label literals, end-of-section dumping, and no-op `.ltorg` with empty pools. Important symbols are sections `a`..`f`, `f2`..`f13`, and `.Ltmp*`. Integration role is literal pool management for ELF syntax.

## `sources/llvm-project/llvm/test/MC/ARM/macho-movwt.s`
Purpose: verifies Mach-O relocation emission for `movw`/`movt` lower/upper 16-bit symbol references with addends in Thumb and ARM. Important symbols are `_x`, paired `movw`/`movt` instructions with `+4` and `+0x1000`, and the expected `ARM_RELOC_HALF` / `ARM_RELOC_PAIR` entries. Integration role is Mach-O relocation encoding for split immediates; risk is high because Mach-O half relocations are non-intuitive and partner ordering matters.

## `sources/llvm-project/llvm/test/MC/ARM/macho-reloc-thumb-local.s`
Purpose: checks a Mach-O data relocation to local Thumb symbols yields the expected odd-address-like encoded value. Important symbols are `_foo`, `_bar`, `_baz`, `.thumb_func`, and data words pointing at those symbols. Integration role is Mach-O treatment of Thumb local symbol addresses/reloctions; study note: the disassembled `.long` content is the observable contract here.

## `sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend-invalid.s`
Purpose: negative tests for Mach-O branch relocations with addends that are out of range or misaligned. Important symbols are `_foo1`..`_foo9`, `b/bl/blx/ble/beq` with large positive/negative addends, and explicit alignment edge cases. Integration role is Mach-O relocation validation at object emission; risk is arithmetic off-by-one or alignment rule regressions, especially for `blx`.

## `sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend.s`
Purpose: positive coverage that Thumb and ARM branch relocations with addends still get the right Mach-O relocation type, even when they become scattered/internal. Important symbols are `_with_thumb`, `_with_arm`, `_dest`, and relocations `ARM_THUMB_RELOC_BR22` / `ARM_RELOC_BR24`. Integration role is Mach-O branch relocation typing with addended symbol references.

## `sources/llvm-project/llvm/test/MC/ARM/macho-word-reloc-thumb.s`
Purpose: checks Thumb-local word and movw/movt relocations in Mach-O around a PC-relative sequence. Important symbols are `_foo`, `_bar`, `LPC2_0`, and `Lconstpool`, with expectations about `movw` textual reconstruction and odd `.long` value. Integration role is Mach-O best-effort prelinked-looking encoding for Thumb relocatables; risk is subtle PC bias and Thumb-bit handling.

## `sources/llvm-project/llvm/test/MC/ARM/mapping-initial.s`
Purpose: verifies the initial mapping symbol emitted for a pure code section is `$a` in ARM mode or `$t` in Thumb mode. Important symbol is the single `add r0, r0, r0`; configuration compares endianness too. Integration role is ELF ARM mapping symbol generation for tools that distinguish code/data in executable sections.

## `sources/llvm-project/llvm/test/MC/ARM/mapping-within-section.s`
Purpose: checks mapping symbols transition within one `.text` section as code/data/ISA state changes. Important directives are `.word`, `.thumb`, `.arm`, `.ascii`, and the expected sequence `$a -> $d -> $t -> $a -> $t -> $d -> $a`. Integration role is fine-grained section annotation for mixed code/data ARM ELF objects.

## `sources/llvm-project/llvm/test/MC/ARM/mappingsymbols.s`
Purpose: top-level mapping-symbol coverage using external input files to test executable, non-executable, RW, data-only, ident, and attribute sections. Important dependencies are `Inputs/1.s` through `Inputs/7.s`, `ident.s`, and `attr.s`; checks mostly assert presence or absence/order of `$a`/`$d`. Integration role is broad ELF mapping symbol policy validation; study note: this file is a harness over unseen fixtures, so only the policy assertions are visible here.

## `sources/llvm-project/llvm/test/MC/ARM/misaligned-blx.s`
Purpose: rejects `blx` from Thumb to a misaligned ARM destination in Mach-O object emission. Important symbols are `_misaligned`, `_aligned`, `_test`, and controlled `.p2align` placement to test both `PC mod 4` states. Integration role is branch relocation/alignment validation for interworking calls; risk is PC-alignment computation bugs.

## `sources/llvm-project/llvm/test/MC/ARM/mode-switch.s`
Purpose: tests `.code 16` / `.code 32` and `.thumb` / `.arm` mode switching within one source stream. Important symbols are `add.w`, `add`, and `adds`, each expected to encode according to the current mode after switches. Integration role is assembler state management for ISA mode changes; low risk but central to mixed-mode assembly correctness.

## `sources/llvm-project/llvm/test/MC/ARM/modified-immediate-fixup-error.s`
Purpose: negative test for ARM modified-immediate fixups that cannot encode a section difference as an immediate. Important symbols are `L1`, `L2`, aligned data layout, and `add r0, r0, #(L1 - L2)`. Integration role is late immediate encoding validation for relocatable expressions.

## `sources/llvm-project/llvm/test/MC/ARM/modified-immediate-fixup.s`
Purpose: positive counterpart proving the same section-difference expression can encode when the value fits ARM modified immediate rules. Important symbols are `L1`, `L2`, and the expected resolved immediate `#260`. Integration role is expression evaluation plus immediate encoding for ARM data-processing instructions.

## `sources/llvm-project/llvm/test/MC/ARM/move-banked-regs.s`
Purpose: extensive positive coverage for `mrs`/`msr` banked-register syntax under the virtualization extension. Important configuration is `-mattr=virtualization` for ARM and Thumb; symbols cover user, fiq, irq, svc, abt, und, mon, hyp banked GPRs and `SPSR_*`/`ELR_hyp`. Integration role is parser and encoder support for architectural banked register moves; risk is table-driven numbering mistakes because many names map to compact encoded indices.

## `sources/llvm-project/llvm/test/MC/ARM/mul-v4.s`
Purpose: regression that classic multiply and long-multiply instructions are accepted already in ARMv4. Important symbols are `mul`, `mla`, `smlal`, `umlal` with flag-setting and conditional forms. Integration role is minimum-architecture gating for multiply families; study note: the file exists because this was previously under-enabled.

## `sources/llvm-project/llvm/test/MC/ARM/multi-section-mapping.s`
Purpose: checks mapping symbols are section-local and restored correctly across `.section`, `.pushsection`, `.popsection`, `.ident`, and ISA changes. Important symbols are `.wibble`, `.starts_thumb`, `.starts_data`, and expected mapping positions in `.text`. Integration role is mapping-symbol bookkeeping across section stack transitions; risk is stale per-section state leakage.

## `sources/llvm-project/llvm/test/MC/ARM/mve-bitops.s`
Purpose: broad MVE bitwise/immediate/element-move coverage, including invalid-immediate negatives and predicated VPT forms. Important configuration compares `+mve` vs `+mve.fp,+fp64`; instruction families include `vorr/vorn/vbic/vand`, `vrev*`, `vmvn`, `veor`, `vmov` lane moves, and `vpst/vpste`-controlled aliases. Integration role is MVE integer datapath encoding and operand validation; risk is that some forms are legal without FP while others reuse FP-enabled syntax, so feature boundaries matter.

## `sources/llvm-project/llvm/test/MC/ARM/mve-float.s`
Purpose: extensive MVE floating-point coverage plus negative cases when `mve.fp` is absent. Important symbols span vector/scalar `vrint*`, `vmul`, `vcmla`, `vfma/vfms`, `vadd`, `vcadd`, `vabd`, many `vcvt*` forms, `vneg/vabs`, `vmaxnma/vminnma`, and IT/VPT-predicated variants. Integration role is MVE FP parser/encoder/feature gating; study note: the interleaved `CHECK-NOFP-NOT` assertions make this file sensitive to accidental instruction leakage into integer-only MVE.

## `sources/llvm-project/llvm/test/MC/ARM/mve-fp-registers.s`
Purpose: matrix test for which FP register operations are available under no-FP, FP32, FP64, FP16, and integer-only MVE configurations. Important symbols include `vldmia/vstmia`, `vpush/vpop`, `vldr/vstr` for `.16`, scalar and double `vmov`, lane moves, and `vmrs apsr_nzcv, fpscr`; dependencies are many `RUN` lines across feature sets. Integration role is feature-model validation for shared FP-register instructions; risk is subtle because some register operations are available via MVE even without scalar FP.

## `sources/llvm-project/llvm/test/MC/ARM/mve-integer.s`
Purpose: positive and negative coverage for MVE integer/vector-immediate, arithmetic, saturating, halving, absolute/negate, reduction, and duplication instructions. Important symbols include `vmov.i*`/`vmov.f32`, `vmul`, `vqrdmulh`, `vqdmulh`, `vsub/vadd`, `vqsub/vqadd`, `vabd`, `vrhadd/vhadd/vhsub`, `vdup`, `vcls/vclz`, `vneg/vabs/vqneg/vqabs`, and VPT-predicated forms. Integration role is core MVE integer encoding suite; study note: even the file named “integer” intentionally includes immediate FP32 materialization because MVE reuses that encoding space.

## `sources/llvm-project/llvm/test/MC/ARM/mve-interleave.s`
Purpose: checks MVE interleaving/deinterleaving structured loads/stores (`vld2x`, `vld4x`, `vst2x`) for widths 8/16/32, writeback, base-register restrictions, and strict q-register list shapes. Important symbols are `vld20/21`, `vld40/41/42/43`, and matching store forms, plus many invalid list/range/addressing cases. Integration role is parser/encoder support for structured memory ops; risk is operand-shape validation because legality depends on both element width and contiguous q-register windows.
