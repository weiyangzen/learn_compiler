## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb-instructions.s`
- Purpose: broad assembler regression for baseline Thumb1/Thumb2 syntax that should parse identically in `thumbv6` and `thumbv7`, plus big-endian encoding/fixup spot checks.
- Important symbols/config: `.syntax unified`, global `_func`, `RUN` lines for `llvm-mc -show-encoding` with `CHECK` and `CHECK-BE`; covers arithmetic, branches, loads/stores, `IT`-free aliases, PC/SP-relative forms, and fixup kinds like `fixup_thumb_adr_pcrel_10`, `fixup_arm_thumb_br`, `fixup_arm_thumb_bl`.
- Dependencies/integration: depends on LLVM MC ARM parser/encoder, alias lowering, endianness byte order, and `FileCheck`; acts as a dense acceptance suite for documented ARM ARM Thumb syntax.
- Risks/study notes: very alias-heavy (`neg` -> `rsbs`, negative `add sp` -> `sub sp`, literal `ldr` normalization); one `CHECK-ERRORS` tag on `orrs` looks unusual and is worth cross-checking against test prefix conventions.

## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions-v8.s`
- Purpose: verifies ARMv8-only T32 encodings and diagnostics against `thumbv8` versus rejection on `thumbv7`.
- Important symbols/config: `RUN` lines compare `CHECK-V8` success with `CHECK-V7` failures for `hlt`, `dcps1/2/3`, ARMv8 barrier operands (`ishld`, `oshld`, `nshld`, `ld`), `sevl`, and ARMv8-only use of `sp` as a general register in some data-processing forms.
- Dependencies/integration: exercises feature gating in the ARM assembler/disassembler and diagnostic ranking for “requires armv8” versus operand-form errors.
- Risks/study notes: useful for studying how the same mnemonic can fail differently on older arches; several checks assert exact multi-line diagnostic text, so wording churn in diagnostics is a maintenance risk.

## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions.s`
- Purpose: the main Thumb2 encoding regression suite for `thumbv7`/Cortex-A8, covering a very large surface of T32 instructions, aliases, IT-block behavior, and fixups.
- Important symbols/config: `.syntax unified`, `_func`, `CHECK`/`CHECK-BE`; validates immediate and shifted-register forms, PC/SP-relative addressing, literal pools, coprocessor ops, barrier aliases, DSP/media ops, predicated encodings, and fixups like `fixup_t2_uncondbranch`, `fixup_t2_condbranch`, `fixup_t2_ldst_pcrel_12`.
- Dependencies/integration: sits at the center of LLVM ARM MC coverage for parser choice, encoding selection, alias canonicalization, endianness, and feature-sensitive spellings; relies on `llvm-mc` and `FileCheck`.
- Risks/study notes: extremely dense and intentionally checks canonical printing, so many lines test parser normalization rather than source preservation; duplicated subsections (`SXTB/SXTH`, `SXTB16`, `SXTH`) suggest historical accumulation and make targeted edits easy to break.

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors.s`
- Purpose: negative A32 tests for BF16 instructions when BF16 and/or NEON features are missing.
- Important symbols/config: `RUN` lines cover `-mattr=+bf16,-neon`, `-mattr=-bf16`, and default `arm`; instructions include `vdot.bf16`, `vmmla.bf16`, vector/scalar `vcvt*.bf16.f32`; check prefixes split `NOBF16`, `NONEON`, and shared `ALL`.
- Dependencies/integration: exercises ARM feature predicates in the assembler and ensures distinct diagnostics for missing BF16 versus missing NEON support.
- Risks/study notes: later scalar conditional converts (`vcvtbeq`, `vcvttne`) are checked only under `ALL`, showing they diagnose as BF16-gated even when vector instructions additionally require NEON.

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors2.s`
- Purpose: malformed A32 BF16 matrix instruction tests for `vfmat.bf16` and `vfmab.bf16`.
- Important symbols/config: uses `-mattr=+v8.6a -show-encoding` and expects only failures; covers wrong register classes (`d` vs `q`), missing lane operands, extra operands, and out-of-range lane index `d0[9]`.
- Dependencies/integration: stresses operand-class validation and diagnostic candidate reporting for newly added BF16 matrix forms.
- Risks/study notes: repeated `q0, q0, q0[3]` cases intentionally probe alternative matcher branches; these tests are sensitive to matcher reordering because notes are checked verbatim.

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32.s`
- Purpose: positive A32 BF16 encoding coverage for dot-product, matrix multiply/accumulate, and BF16 conversion instructions.
- Important symbols/config: enabled via either `+bf16,+neon` or `+v8.6a`; checks `vdot.bf16`, `vmmla.bf16`, `vcvt.bf16.f32`, conditional scalar converts, `vfmat.bf16`, `vfmab.bf16`, and lane forms using `dN[idx]`.
- Dependencies/integration: validates that both explicit feature enablement paths reach the same encoder behavior; important for ARM extension tables and alias/canonical printing.
- Risks/study notes: matrix ops distinguish full `q` operands from lane-sourced `d` operands, so this file pairs naturally with `errors2` when debugging matcher constraints.

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32-errors.s`
- Purpose: negative Thumb BF16 coverage when `thumbv8` lacks `+bf16`.
- Important symbols/config: checks the same BF16 families as the A32 error file but in T32 syntax; unconditional vector ops produce hard “instruction requires” errors, while conditional scalar converts are matched as notes in the shown diagnostic stream.
- Dependencies/integration: verifies Thumb feature gating and conditional-instruction diagnostic behavior under the T32 parser.
- Risks/study notes: the note-style expectations for `vcvtbeq`/`vcvttne` imply matcher ambiguity or predication-specific fallback; this is fragile if diagnostic prioritization changes.

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32.s`
- Purpose: positive Thumb BF16 encoding checks for scalar BF16 conversion forms in `thumbv8`.
- Important symbols/config: enabled with `+bf16,+neon` or `+v8.6a`; tests `vcvt.bf16.f32 d1, q3` plus predicated scalar forms inside explicit `it eq` / `it ne` blocks.
- Dependencies/integration: focuses on Thumb encoding byte order and IT-block compatibility for BF16 conversion instructions.
- Risks/study notes: narrower than the A32 positive file; notably it does not cover Thumb BF16 vector dot/matrix forms, so failures there would be caught elsewhere.

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-arm-fixup.s`
- Purpose: object-level verification that ARM-mode big-endian fixups are applied with correct byte order in emitted section contents.
- Important symbols/config: `armeb-eabi`, `-filetype=obj`, `llvm-objdump -s`; sections isolate fixup kinds such as conditional/unconditional `bl`, `blx`, branches, PC-relative load/ADR variants, `movw`/`movt`, and raw `FK_Data_{1,2,4}` deltas.
- Dependencies/integration: tests assembler fixup application and endianness handling after relocation resolution, not just pretty-printed encodings.
- Risks/study notes: section-local labels and fixed addends make expected bytes easy to audit; best study file for mapping symbolic fixup names to concrete big-endian output.

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb-fixup.s`
- Purpose: equivalent big-endian object-content checks for Thumb/Thumb1 fixups.
- Important symbols/config: `armeb-eabi`, `.code 16`, `.thumb_func`; covers `fixup_arm_thumb_bl`, `blx`, short branch, conditional branch, `cbz`, literal `ldr`, and Thumb `adr`.
- Dependencies/integration: validates correct halfword ordering and fixup calculation for Thumb encodings in BE object emission.
- Risks/study notes: concise mapping between fixup kind and final bytes; useful baseline before debugging wider Thumb2 BE cases.

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb2-fixup.s`
- Purpose: big-endian object checks for Thumb2-specific fixups and immediate encoding.
- Important symbols/config: `thumbeb-eabi`; covers T32 `movw`, `movt`, wide conditional/unconditional branches, and a shifted-operand immediate case (`fixup_t2_so_imm` via `.equ val,0x37373737`).
- Dependencies/integration: exercises T32 fixup emission paths that differ from both ARM and narrow Thumb.
- Risks/study notes: the `ldst_precel_12`/`adr_pcrel_12` sections have no explicit `CHECK` lines, so this file is weaker there than its ARM counterpart; likely intended to catch assembly failures more than bytes for those cases.

## `sources/llvm-project/llvm/test/MC/ARM/bkpt.s`
- Purpose: verifies default immediate printing for `bkpt` in both Thumb and ARM syntax modes.
- Important symbols/config: `-filetype asm`; symbols `thumb_default_bkpt`, `normal_bkpt`, `arm_default_bkpt`; checks bare `bkpt` canonicalizes to `bkpt #0`.
- Dependencies/integration: covers assembly-to-assembly printing rather than object encoding.
- Risks/study notes: small but useful alias/canonicalization regression; it ensures default immediates are preserved consistently across instruction sets.

## `sources/llvm-project/llvm/test/MC/ARM/bracket-darwin.s`
- Purpose: negative parser test for bracket-expression syntax on Darwin ARM.
- Important symbols/config: `not llvm-mc -triple arm-apple-darwin`; single directive `.byte [4-3]`; expects `brackets expression not supported on this target`.
- Dependencies/integration: tests target-specific expression parsing policy, not instruction encoding.
- Risks/study notes: this pairs with `bracket-exprs.s`; together they show bracket syntax is accepted on generic ELF-ish targets but intentionally rejected on Darwin.

## `sources/llvm-project/llvm/test/MC/ARM/bracket-exprs.s`
- Purpose: positive parser/evaluator test for bracketed expressions in ARM assembly conditionals and data directives.
- Important symbols/config: `arm-unknown-linux`; `.if [~0 >> 63] == 1` and nested bracket arithmetic; expected emitted `.byte 1` and `.byte 3`.
- Dependencies/integration: exercises expression folding in the MC assembler frontend.
- Risks/study notes: demonstrates that bracket syntax participates in normal constant folding, including nesting; useful when debugging preprocessor-like expression behavior.

## `sources/llvm-project/llvm/test/MC/ARM/branch-disassemble.s`
- Purpose: disassembly regression ensuring branch immediates are printed correctly for ARM and Thumb from actual object code.
- Important symbols/config: dual `RUN` lines for `cortex-a9` ARM and `cortex-m3` Thumb; local label `.Lbranch`; checks `b.w`/`b` disassembly shows correct target address and `imm` field comments.
- Dependencies/integration: crosses assembler and objdump disassembler; validates PC bias differences between ARM and Thumb.
- Risks/study notes: immediate comments differ (`#4` ARM vs `#8` Thumb) for the same source layout, which makes this a good compact study case for ISA-specific PC semantics.

## `sources/llvm-project/llvm/test/MC/ARM/cde-fp-vec.s`
- Purpose: CDE floating-point/vector instruction coverage across FP-only and MVE-capable configurations, including invalid IT-block use.
- Important symbols/config: multiple `RUN` modes (`+fp-armv8`, `+fp-armv8d16sp`, `+mve`, `+cdecp0/+cdecp1`); tests `vcx1/2/3` and `a` variants on `s`, `d`, and `q` registers; `CHECK-MVE` versus `ERROR-FP`/`ERROR-MVE`.
- Dependencies/integration: exercises CDE extension matching, register-class gating, immediate range checks, and predicability rules under Thumbv8M/Thumbv8.1M.
- Risks/study notes: one file covers several orthogonal axes, so failures can come from feature selection, predication, or operand class; the split prefixes are key to reading it correctly.

## `sources/llvm-project/llvm/test/MC/ARM/cde-integer.s`
- Purpose: positive and negative coverage for integer CDE/GCP instructions plus IT-block predication rules.
- Important symbols/config: uses `+cdecp0/+cdecp1`; validates GCP `mrc`/`mcr2`, CDE `cx1/cx2/cx3` and dual-register `d/da` forms, predicated `ae` spellings, APSR operand acceptance, and detailed failures for wrong coprocessor config, immediate range, register class, and consecutive-register constraints.
- Dependencies/integration: directly exercises ARM MC’s custom operand validators for CDE integer instructions and Thumb IT predicability checks.
- Risks/study notes: this is the most complete CDE integer matcher spec in the prompt; dual-register forms require even, consecutive GPR pairs and are easy to break during parser refactors.

## `sources/llvm-project/llvm/test/MC/ARM/cde-vec-pred.s`
- Purpose: tests VPT-block predication semantics for MVE-flavored CDE vector instructions.
- Important symbols/config: `thumbv8.1m.main`, `+mve.fp`, `+cdecp0/+cdecp1`; checks `vptete`/`vpte` plus `vcx1t`, `vcx1ae`, `vcx2t`, `vcx2ae`, `vcx3at`, `vcx3e`, then negative cases for missing expected `t` predication and wrong register class.
- Dependencies/integration: couples MVE predicate-state tracking with CDE vector instruction decoding.
- Risks/study notes: unlike normal IT tests, errors here are about VPT predicate letters (`t`/`e`/none); useful if predicate-state bugs appear only with MVE encodings.

## `sources/llvm-project/llvm/test/MC/ARM/clrm-asm.s`
- Purpose: assembler test for `clrm` register-list parsing, canonical ordering, and encoding.
- Important symbols/config: `thumbv8.1m.main-none-eabi`; checks compact and full register sets including `lr`/`apsr`, and rejects `sp`/`r13`; verifies unordered input prints canonically without an ordering error.
- Dependencies/integration: exercises register-list normalization and special handling of APSR in the ARM parser/encoder.
- Risks/study notes: semantic rule is not simple ascending textual order; the assembler canonicalizes acceptable sets, so list normalization logic matters more than source order.

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error.s`
- Purpose: negative relocatable-expression test for `cmp` immediate folding with an undefined symbol inside a shifted subtraction.
- Important symbols/config: `cmp r0, #(l1 - unknownLabel + 4) >> 2`; expects `error: expected relocatable expression`.
- Dependencies/integration: tests MC expression classification before encoding an ARM immediate.
- Risks/study notes: specifically targets non-relocatable arithmetic after combining undefined-symbol subtraction with shift; useful for diagnosing fixup-folding guardrails.

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error2.s`
- Purpose: tighter negative test for undefined symbol subtraction in `cmp` immediate expressions.
- Important symbols/config: `cmp r0, #(l1 - unknownLabel)`; expects `symbol 'unknownLabel' can not be undefined in a subtraction expression`.
- Dependencies/integration: checks earlier-stage symbol-resolution diagnostics than the previous file.
- Risks/study notes: complements the first error test by separating pure subtraction invalidity from later “relocatable expression” rejection.

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup.s`
- Purpose: positive regression for PR18931 showing local-label differences can fold into a `cmp` immediate.
- Important symbols/config: `cmp r2, #(l2 - l1 + 4) >> 2` with adjacent `l1`/`l2`; disassembly must show `cmp r2, #1`.
- Dependencies/integration: validates assembler constant folding through label arithmetic into a legal ARM immediate.
- Risks/study notes: minimal but important proof that local symbolic arithmetic should not force relocations when fully resolvable.

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup2.s`
- Purpose: companion positive regression folding a raw label difference into zero.
- Important symbols/config: `cmp r2, #(l2 - l1)` with adjacent labels; disassembly expectation is `cmp r2, #0`.
- Dependencies/integration: same expression-folding path as the prior file, without shift/add decoration.
- Risks/study notes: isolates the simplest successful subtraction case, which helps bisect failures between subtraction handling and later arithmetic transforms.

## `sources/llvm-project/llvm/test/MC/ARM/coff-file.s`
- Purpose: COFF object test for `.file` symbol emission and auxiliary filename records on Thumb Windows.
- Important symbols/config: `thumbv7-windows`; emits three `.file` directives with varying lengths; checked via `llvm-objdump -t` and `llvm-readobj --symbols`.
- Dependencies/integration: targets COFF backend symbol-table layout, especially `IMAGE_SYM_DEBUG` file records and multi-aux handling.
- Risks/study notes: filenames crossing the 18-byte aux-entry boundary are the main coverage point; useful for backend writers touching COFF symbol serialization.

## `sources/llvm-project/llvm/test/MC/ARM/coff-relocations.s`
- Purpose: COFF relocation coverage for Thumb Windows Itanium ABI, spanning branches, MOVW/MOVT, absolute/imagerel/secrel data references, and section-relative data.
- Important symbols/config: `thumbv7-windows-itanium`; symbols `branch24t_0`, `branch24t_1`, `branch20t`, `blx23t`, `mov32t`, `addr32`, `addr32nb`, `secrel`; checks relocation kinds like `IMAGE_REL_ARM_BRANCH24T`, `MOV32T`, `ADDR32`, `ADDR32NB`, `SECREL`, `REL32`.
- Dependencies/integration: integrates assembler, COFF reloc emitter, disassembler, and data dump; one of the better end-to-end object-format tests here.
- Risks/study notes: typo `CHECK-ENCODING-NEXR` may reduce coverage for one `bl` line; otherwise this file is a strong map from syntax forms to Windows ARM relocation types.

## `sources/llvm-project/llvm/test/MC/ARM/comment.s`
- Purpose: lexer/parser regression ensuring `@` is treated as a comment delimiter in ARM assembly, except where explicitly allowed by `.symver`.
- Important symbols/config: tests branch operands like `boo@plt`, data refs `bar@got`, inline junk after operands, and `.symver definedX, name@...` forms; checks no parser errors and canonical printed output without stray `@` tokens.
- Dependencies/integration: exercises ARM-specific lexer behavior and parser state recovery after `.symver`.
- Risks/study notes: good file for studying target-specific tokenization differences; success criteria are mostly absence of accidental symbol suffix capture.

## `sources/llvm-project/llvm/test/MC/ARM/compact-unwind-signal-frame.s`
- Purpose: Mach-O unwind-format regression proving signal frames fall back to DWARF unwind encoding instead of compact ARM unwind.
- Important symbols/config: `armv7k-apple-ios`; `_f` with `.cfi_startproc`, `.cfi_signal_frame`, `bx lr`; `llvm-objdump --macho --unwind-info --dwarf=frames` checks compact encoding `0x04000000` and CIE augmentation `"zRS"`.
- Dependencies/integration: crosses MC CFI emission, Mach-O compact unwind generation, and DWARF CIE augmentation handling.
- Risks/study notes: compact-unwind/DWARF interaction is backend-specific; this file is narrowly scoped but high value for exception/unwind correctness.

## `sources/llvm-project/llvm/test/MC/ARM/complex-operands.s`
- Purpose: verifies complex expressions inside ARM immediate operand modifiers survive parsing and print canonically.
- Important symbols/config: data block `.L_table_begin`/`.L_table_end`; both `arm_function` and `thumb_function` use `mov r0, #:lower16:((.L_table_end - .L_table_begin) >> 2)` before `blx return`.
- Dependencies/integration: tests expression folding plus ARM-specific `:lower16:` syntax across ARM and Thumb functions.
- Risks/study notes: important example that MC should preserve complex symbolic structure in asm output rather than prematurely simplify formatting.

## `sources/llvm-project/llvm/test/MC/ARM/coproc-diag.s`
- Purpose: regression ensuring VFP/NEON coprocessor numbers do not spuriously trigger operand errors on older ARM targets.
- Important symbols/config: `armv5` and `armv6`; uses `ldc p10`, `ldc2 p11`, `ldcl p11`; only check is absence of `invalid operand` diagnostics.
- Dependencies/integration: touches coprocessor operand acceptance rules independent of later architectural feature gating.
- Risks/study notes: very small sanity check, but useful because p10/p11 are special-cased in newer profiles and easy to over-restrict globally.

## `sources/llvm-project/llvm/test/MC/ARM/coprocessors.s`
- Purpose: matrix test for which coprocessor numbers are accepted on different ARM/Thumb architectures.
- Important symbols/config: compares `armv7`, `thumbv7`, `armv8`, `thumbv8`, and `thumbv8.1m.main`; probes `mrc` with `p0` through `p15`; prefixes partition accepted ranges `01234567CD`, `89`, `AB`, `EF`.
- Dependencies/integration: codifies architectural coprocessor namespace rules in the ARM parser.
- Risks/study notes: acceptance changes across architecture families are the whole point; this is a good lookup table when feature-gating coprocessor operands.

## `sources/llvm-project/llvm/test/MC/ARM/cortex-r52-nofp.s`
- Purpose: confirms Cortex-R52 with `+nosimd+nofp.dp` still accepts a scalar VFP instruction.
- Important symbols/config: same `vadd.f32 s0, s1, s2` assembled once with explicit no-SIMD/no-double-precision flags and once with defaults; checks no `VPF2` error appears.
- Dependencies/integration: tests CPU/feature-model composition rather than encoding variety.
- Risks/study notes: the key nuance is that `nofp.dp` does not eliminate all FP support; this guards against overly aggressive feature disabling.

## `sources/llvm-project/llvm/test/MC/ARM/cps.s`
- Purpose: architecture-sensitive test for `cps`/`cpsie` encodings and diagnostics across Thumb variants.
- Important symbols/config: positive runs for `thumbv6t2`, `thumbv7a/r`, `thumbv8a`; negative runs for `thumbv7m` and `thumbv6`; instructions `cpsie f`, `cpsie i, #3`, `cps #0`.
- Dependencies/integration: checks feature gating (`thumb2`, `arm-mode`) and M-class semantic restrictions, plus exact encodings where valid.
- Risks/study notes: one file mixes encoding checks with multi-candidate diagnostic notes; helpful when debugging matcher selection for instructions legal in some Thumb subsets but not others.

## `sources/llvm-project/llvm/test/MC/ARM/cpu-test.s`
- Purpose: tests `.cpu` directive state changes affecting accepted instructions and pretty-printed CPU name.
- Important symbols/config: switches from `.cpu cortex-a8` to `.cpu arm9` to invalid `.cpu foobar` to `.cpu cortex-m3`; checks `dsb` accepted only under a CPU with barrier support and `sub sp,#16` after Cortex-M3 selection.
- Dependencies/integration: exercises target-feature recomputation during assembly, not just initial triple parsing.
- Risks/study notes: useful compact repro for “instruction legality changed after `.cpu` directive” bugs; also confirms unknown CPU diagnostics do not abort later directive parsing immediately.
