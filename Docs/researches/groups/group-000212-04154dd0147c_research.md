## `sources/binutils-gdb/gas/scfi.c`
- Purpose: core SCFI engine for synthesizing DWARF CFI from `ginsn` streams when both `TARGET_USE_SCFI` and `TARGET_USE_GINSN` are enabled; otherwise it reports unsupported-target errors.
- Important symbols: `REG_CFA`, `MAX_NUM_SCFI_REGS`, `cfi_regloc`, `scfi_op`, `scfi_state`; `regs[]` models user-visible unwind state, `scratch[]` tracks transient SP copies, `stack_size` and `traceable_p` gate whether CFA/SP reasoning remains valid.
- Main flow: `gen_scfi_ops` symbolically executes one `ginsn`, attaches SCFI ops to that instruction, and mutates state; `forward_flow_scfi_state` propagates state through CFG basic blocks; `backward_flow_scfi_state` inserts `DW_CFA_remember_state` / `DW_CFA_restore_state` at control-flow joins; `scfi_emit_dw2cfi` finally emits pseudo-CFI.
- Dependencies: heavy on `ginsn`/CFG APIs, DWARF op constants from `dw2gencfi.h`, emitter hooks in `scfidw2gen.h`, and `frchain_now->frch_ginsn_data` from subsegment state.
- Integration role: bridges analyzed machine-independent instruction IR into assembler-side `.cfi_*` generation, including function begin/end markers and externally injected `CFI_label` / `CFI_signal_frame`.
- Risks: heuristic-only model rejects or warns on unsupported stack patterns, FP-as-scratch, asymmetrical restores, and divergent CFG states; `scfi_op_add_cfi_restore_state` has an explicit FIXME about insertion order; state equality uses `memcmp` over structs, so layout/initialization discipline matters.
- Study notes: key rules are encoded in `verify_heuristic_traceable_stack_manipulation`, `verify_heuristic_traceable_reg_fp`, and `verify_heuristic_symmetrical_restore_reg`; SP-based and FP-based CFA tracking are treated differently.

## `sources/binutils-gdb/gas/scfi.h`
- Purpose: public interface for SCFI synthesis and emission.
- Important symbols: `scfi_ops_cleanup`, `scfi_op_add_cfi_label`, `scfi_op_add_signal_frame`, `scfi_emit_dw2cfi`, `scfi_synthesize_dw2cfi`.
- Dependencies: includes `as.h` and `ginsn.h`; exposes `ginsnS`, `symbolS`, `gcfgS`, `gbbS`.
- Integration role: separates SCFI internals from callers that only need to add special ops or trigger synthesis/emission.
- Risks: header exposes `scfi_opS`-typed cleanup without defining the struct here, so type visibility depends on broader GAS headers.
- Study notes: comments clarify that some SCFI ops are parser-inserted rather than synthesized.

## `sources/binutils-gdb/gas/scfidw2gen.c`
- Purpose: parser/emitter glue for synthesized CFI mode; handles allowed `.cfi_*` pseudos and ignores most user-authored CFI directives when `flag_synth_cfi` is active.
- Important symbols: `scfi_pseudo_table`, `dot_scfi_ignore`, `scfi_process_cfi_label`, `scfi_process_cfi_signal_frame`, `scfi_dot_cfi_startproc`, `scfi_dot_cfi_endproc`, `scfi_dot_cfi`.
- Dependencies: DWARF/CFI helpers like `cfi_new_fde`, `cfi_add_CFA_*`, `cfi_add_label`, target hooks `tc_cfi_*`, and ginsn phantom creation via `ginsn_new_phantom`.
- Integration role: converts SCFI-generated ops into the existing CFI machinery and registers the pseudo-op table used during assembly parsing.
- Risks: deliberately ignores most manual CFI directives and warns only once; a mixed manual/synthesized CFI input can silently lose intended directives except for supported exceptions.
- Study notes: `CFI_label` and `CFI_signal_frame` are preserved by materializing phantom ginsns so they fit the same later emission pass.

## `sources/binutils-gdb/gas/scfidw2gen.h`
- Purpose: declarations for SCFI-to-DWARF emission support.
- Important symbols: `scfi_pseudo_table`, `scfi_dot_cfi_startproc`, `scfi_dot_cfi_endproc`, `scfi_dot_cfi`.
- Dependencies: `as.h` and `dwarf2.h`.
- Integration role: lets parser/emitter code call the SCFI-specific start/endproc and generic CFI emission helpers.
- Risks: none visible beyond normal API coupling to assembler-global CFI state.
- Study notes: this header is purely glue-facing; SCFI state logic lives elsewhere.

## `sources/binutils-gdb/gas/sframe-opt.c`
- Purpose: relax/optimize SFrame FRE/FDE encoding widths before final emission.
- Important symbols: `sframe_estimate_size_before_relax`, `sframe_relax_frag`, `sframe_convert_frag`; subtype low bits encode current fragment width.
- Dependencies: `support_sframe_p`, `fragS`, symbol-expression access via `symbol_get_value_expression` / `resolve_symbol_value`, and SFrame bitfield macros from `sframe.h`.
- Integration role: participates in GAS frag relaxation for SFrame metadata, distinguishing FRE start-address fragments from FDE function-info fragments by expression opcode.
- Risks: logic assumes only `O_modulus` and `O_absent` cases; malformed expressions hit `gas_assert`/`abort`; encoding width thresholds are tightly bound to SFrame limits.
- Study notes: FDE function-info fragments always become one byte; FRE address fragments select 1/2/4-byte encodings based on resolved size limits.

## `sources/binutils-gdb/gas/stabs.c`
- Purpose: generic STABS directive parsing and assembler-generated STABS debug emission.
- Important symbols: `s_stab_generic`, `get_stab_string_offset`, `aout_process_stab`, `stabs_generate_asm_file`, `stabs_generate_asm_lineno`, `stabs_generate_asm_func`, `stabs_generate_asm_endfunc`.
- Dependencies: subsection management (`subseg_set`, `subseg_new`), symbol creation, ECOFF/a.out stab constants, listing hooks, and the `notes` obstack for temporary names.
- Integration role: supports both explicit `.stab*` directives and auto-generated file/line/function stabs for `-gstabs` assembly.
- Risks: several paths reparse synthetic directive strings instead of building structures directly; memory handling relies on obstack state; debug output shape differs depending on `SEPARATE_STAB_SECTIONS` and object format hooks.
- Study notes: file/line generation uses fake labels and current-function tracking so `N_SLINE` can be function-relative when inside `.func`.

## `sources/binutils-gdb/gas/subsegs.c`
- Purpose: manage sections, subsections, frag chains (`frchainS`), and per-section metadata during assembly.
- Important symbols: global `frchain_now`; lifecycle `subsegs_begin` / `subsegs_end`; section switching via `subseg_change`, `subseg_set_rest`, `subseg_new`, `subseg_force_new`, `subseg_set`; helpers `section_symbol`, `seg_not_empty_p`.
- Dependencies: BFD section APIs, obstacks, frag allocation, global `now_seg`/`now_subseg`, and `segment_info_type`.
- Integration role: central allocator/router for fragment streams; also stores per-frchain CFI and ginsn side data (`frch_cfi_data`, `frch_ginsn_data`) used by SCFI and debug code.
- Risks: many invariants are enforced by `gas_assert`; subsection lookup is linear within a section; leak-cleanup path manually resets BFD userdata to avoid stale pointers for fuzzing.
- Study notes: `subseg_set_rest` is the only frchain constructor; subsection chains stay sorted by subsection number.

## `sources/binutils-gdb/gas/subsegs.h`
- Purpose: declarations and data structures for subsection/frag-chain management.
- Important symbols: `struct frchain`, `frchain_now`, `segment_info_type`, `seg_info(sec)` macro, `section_symbol`.
- Dependencies: `obstack.h`; forward declarations of CFI and ginsn side-data structs.
- Integration role: defines where per-subsection fixups, frags, CFI data, ginsn data, and per-section debug state live.
- Risks: several bitfields/unions are shared by unrelated subsystems (`stab_string_size`, ELF data pointer), so consumers must respect context.
- Study notes: `segment_info_type` is the main per-BFD-section extension object attached through `bfd_section_userdata`.

## `sources/binutils-gdb/gas/symbols.c`
- Purpose: full GAS symbol-table implementation, including lightweight local symbols, expression resolution, cloning, local-label schemes, and symbol attribute management.
- Important symbols: `struct symbol_flags`, `struct local_symbol`, `struct symbol`, `struct xsymbol`; globals `symbol_rootP`, `symbol_lastP`, `notes`; creation paths `symbol_new`, `symbol_create`, `local_symbol_make`; resolution via `resolve_symbol_value`; definition via `colon`.
- Dependencies: BFD symbols/sections, hash tables, obstacks, expression operators, subsection state, write/reloc support, and SCFI hook `ginsn_frob_label` under `flag_synth_cfi`.
- Integration role: foundational infrastructure used across parsing, fixups, relocation generation, debug emission, and section/subsection handling.
- Risks: highly stateful code with many object-format/target hooks; local-vs-full symbol dual representation complicates invariants; recursive expression resolution must avoid loops and preserve relocation semantics; cloning/shadow symbols can be subtle.
- Study notes: important subsystems are worth reading separately: local-symbol compression, weak/weakref handling, forward-reference cloning, `$`/`fb` label encoding, and complex relocation stringification under `OBJ_COMPLEX_RELC`.

## `sources/binutils-gdb/gas/symbols.h`
- Purpose: public symbol API for GAS internals.
- Important symbols: allocation helpers on `notes`; symbol lookup/creation functions; value/segment/flag accessors `S_*`; local-label helpers; chain manipulation; expression/frag accessors; usage/written/resolved markers.
- Dependencies: shared GAS types like `symbolS`, `segT`, `fragS`, `expressionS`, `asymbol`.
- Integration role: exposes almost every symbol-table service needed by parsers, emitters, relaxers, and object-format backends.
- Risks: API surface is large and stateful; many callers can implicitly promote local symbols into full symbols.
- Study notes: `S_*` accessors replace old macro-style access and hide dual local/full symbol representations.

## `sources/binutils-gdb/gas/tc.h`
- Purpose: machine-dependent assembler interface contract.
- Important symbols: target hooks such as `md_assemble`, `md_apply_fix`, `md_number_to_chars`, `md_estimate_size_before_relax`, `md_convert_frag`, `md_undefined_symbol`; target pseudo table `md_pseudo_table`.
- Dependencies: target backends must provide these hooks or rely on fallback defaults guarded by `#ifndef`.
- Integration role: defines the ABI between generic GAS core and architecture-specific implementations.
- Risks: behavior varies heavily by target; missing overrides fall back to generic stubs that may be incorrect for a backend unless intentionally supported.
- Study notes: many files in this subset call `md_number_to_chars` or `md_undefined_symbol`, so this header is the visible contract for those interactions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub-carry.s`
- Purpose: positive assembly test for AArch64 carry-propagating add/sub aliases: `adc`, `adcs`, `sbc`, `sbcs`, `ngc`, `ngcs`.
- Important symbols/configuration: plain instruction matrix over `w`/`x` widths and `zr` operands; no macros.
- Dependencies: AArch64 parser/encoder for add-subtract-with-carry instructions and aliases.
- Integration role: verifies accepted operand combinations, especially zero-register placements and unary negated-carry aliases.
- Risks: no negative cases or expected-output annotations in this file; coverage is syntax/encoding acceptance only.
- Study notes: useful as a minimal operand-space smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub.s`
- Purpose: broad positive test for AArch64 add/sub extended-register and shifted-register forms plus aliasing behavior.
- Important symbols/configuration: macro stack `adjust_rm`, `do_addsub_ext`, `do_extend`, `do_addsub_shift`, `do_shift`; uses `.irp` loops to sweep opcodes, widths, `SP/WSP`, `ZR`, extends, shifts, and shift amounts.
- Dependencies: assembler macro engine and AArch64 operand parsing/alias selection.
- Integration role: high-combinatorics regression test for operand normalization and encoding distinctions between extended-register and shifted-register forms.
- Risks: macro-heavy structure can hide which individual combinations are intended to fail or alias differently; comments note TODO for immediate forms.
- Study notes: comments document one subtle rule: 64-bit instructions use `Wm` vs `Xm` depending on explicit/implicit extension kind.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/adr_1.s`
- Purpose: boundary/error-oriented test for `adr` immediate range handling.
- Important symbols/configuration: single `adr x1, bar + 0x80000000`.
- Dependencies: AArch64 relocation/expression validation for `adr`.
- Integration role: likely intended to provoke range checking around a large addend rather than general instruction coverage.
- Risks: without companion `.l`/`.d` files here, exact expected diagnostic is external.
- Study notes: this is a focused edge-case file, not a functional matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-across.s`
- Purpose: positive test for Advanced SIMD “across lanes” reductions.
- Important symbols/configuration: macro `asimdall`; sweeps `saddlv`, `uaddlv`, `smaxv`, `umaxv`, `sminv`, `uminv`, `addv`, `fmaxnmv`, `fminnmv`, `fmaxv`, `fminv` across legal lane shapes.
- Dependencies: AArch64 AdvSIMD parser for reduction op/element-type combinations.
- Integration role: validates accepted destination scalar classes and vector lane widths.
- Risks: only legal forms are present; invalid shape rejection is covered elsewhere if at all.
- Study notes: concise example of using `.irp` to encode opcode/type cross-products.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-armv8_3.s`
- Purpose: positive test for ARMv8.3 complex arithmetic AdvSIMD instructions, mainly `fcmla` and `fcadd`.
- Important symbols/configuration: macros `three_same`, `three_element`, `three_same_rot`; rotates over `0/90/180/270` for `fcmla` and `90/270` for `fcadd`.
- Dependencies: ARMv8.3 feature support in the AArch64 assembler.
- Integration role: exercises both three-same and indexed-element encodings across lane sizes.
- Risks: assumes feature gating is handled by the test harness or assembler options not shown here.
- Study notes: `advsimd-compnum.s` reuses this file via `.include`, so it is a shared test-data source.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-compnum.s`
- Purpose: extends complex-number instruction coverage by including the ARMv8.3 base test and adding non-rotating `fadd` variants.
- Important symbols/configuration: `.include "advsimd-armv8_3.s"` and macro `three_same_no_rot`.
- Dependencies: include-path resolution and same AdvSIMD complex-number parser support as the included file.
- Integration role: composes shared coverage rather than duplicating the full `fcmla` / `fcadd` matrix.
- Risks: test intent depends on the included file content; changes there affect this file transitively.
- Study notes: useful example of testsuite reuse via textual include.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-copy.s`
- Purpose: extensive positive/disassembly test for AdvSIMD copy/move lane operations.
- Important symbols/configuration: covers `dup`, `smov`, `umov`, `mov` aliases, `ins` from GPRs and vectors; includes raw `.inst` encodings to verify disassembly when ignored immediate bits are nonzero.
- Dependencies: operand parser, alias selection, lane-index validation, and disassembler pretty-printing.
- Integration role: regression coverage for both source-level assembly acceptance and disassembly normalization of architecturally ignored bits.
- Risks: mixes encoding and disassembly concerns in one file; alias expectations live outside this source.
- Study notes: comments call out ignored imm fields, which is the most ABI/tooling-relevant aspect here.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax-illegal.s`
- Purpose: negative test for illegal `famax` / `famin` forms.
- Important symbols/configuration: grouped bad cases for operand mismatch, disallowed types, wrong arity, spelling errors, missing qualifiers, and out-of-range register numbers.
- Dependencies: parser diagnostics for new AdvSIMD min/max instructions.
- Integration role: ensures the assembler rejects malformed syntax and illegal type combinations, not just encodes happy paths.
- Risks: exact diagnostic strings are external; this file alone does not document expected messages.
- Study notes: the structure makes it easy to map parser responsibilities by failure category.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax.s`
- Purpose: positive test for valid `famax` / `famin` vector forms plus explicit reserved-encoding probes.
- Important symbols/configuration: legal combinations over `.4h`, `.8h`, `.2s`, `.4s`, `.2d`; raw `.inst` lines mark reserved `Q=0, sz=1` encodings.
- Dependencies: assembler parser and disassembler/decoder behavior for reserved encodings.
- Integration role: complements the illegal file by covering accepted forms and reserved instruction words.
- Risks: reserved `.inst` values bypass parser validation, so they primarily test decode/objdump paths rather than mnemonic acceptance.
- Study notes: comments make the reserved-bit intent explicit.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp16.s`
- Purpose: broad positive test for half-precision floating-point AdvSIMD and scalar FP instructions, while also covering single/double variants of many ops.
- Important symbols/configuration: many macros (`three_same`, `sthree_same`, `tworeg_zero`, `tworeg_misc`, `indexed_elem`, `across_lanes`, `scalar_pairwise`, `shift_imm`, etc.) generate large opcode/type matrices.
- Dependencies: FP16 feature support plus general AdvSIMD FP parser coverage.
- Integration role: major regression corpus for vector/scalar FP instruction families, modified immediates, indexed elements, reductions, pairwise ops, and shift-immediate conversions.
- Risks: dense macro expansion makes debugging failures harder; this is coverage-heavy but not self-describing on expected encodings.
- Study notes: comments are organized by architectural instruction class, which is the best entry point for reading it.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8-fail.s`
- Purpose: negative test for AArch64 FP8/vector instructions.
- Important symbols/configuration: macros `cvrt_lowerhalf` and `cvrt_upperhalf` generate invalid destination/source shape combinations; also covers illegal `fscale`, `fcvtn`, and `fcvtn2` forms.
- Dependencies: parser/feature support for FP8 mnemonics and operand validation.
- Integration role: guards the front end against accepting wrong lane counts, widths, or operand shapes for newly added FP8 instructions.
- Risks: comments identify the single valid form inside invalid groups; harness must distinguish those cases correctly if reused.
- Study notes: the file is organized around semantic instruction classes rather than raw mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8.s`
- Purpose: positive test for AArch64 FP8 vector instructions.
- Important symbols/configuration: macros `cvrt_lowerhalf`, `cvrt_upperhalf`, `fscale_gen`, `fcvtn_to_fp8`; covers source/destination register extremes and both half/single-precision narrowing cases.
- Dependencies: FP8 mnemonic support and vector element-shape parsing.
- Integration role: happy-path counterpart to `advsimd-fp8-fail.s`.
- Risks: focuses on operand/register variety more than boundary immediates or negative cases.
- Study notes: `fcvtn` vs `fcvtn2` separation encodes lower-half vs upper-half narrowing behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut-illegal.s`
- Purpose: negative test for `luti2` / `luti4` lookup-table instructions.
- Important symbols/configuration: bad cases for operand mismatch, wrong types, disallowed shapes, wrong operand count, spelling, missing qualifiers, bad indexing, out-of-range operands, incorrect register stride, and structurally wrong tuple operands.
- Dependencies: parser support for LUTI syntax, vector list operands, and lane indexing.
- Integration role: stresses parser diagnostics for a structurally unusual instruction family with tuple operands.
- Risks: because the syntax is rich, failures may shift if parser precedence or tuple parsing changes.
- Study notes: especially useful for understanding the required operand form: destination vector, table tuple, indexed vector element.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut.s`
- Purpose: positive test for valid `luti2` / `luti4` instructions.
- Important symbols/configuration: covers `.16b` and `.8h` forms, tuple sizes of one vs two vectors, index extremes, and register extremes.
- Dependencies: same LUTI parser support as the illegal companion file.
- Integration role: confirms accepted shapes and tuple arity for both instructions.
- Risks: no raw encoding probes; purely mnemonic acceptance coverage.
- Study notes: the file is small but clarifies the legal tuple/register/index combinations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-misc.s`
- Purpose: positive test for AdvSIMD integer “miscellaneous” unary ops like `abs`, `neg`, `sqabs`, `sqneg`.
- Important symbols/configuration: macro `asimdabs`; loops over opcode set and vector element types from `8b` through `2d`.
- Dependencies: AdvSIMD integer unary instruction parsing.
- Integration role: compact smoke test for a basic opcode family.
- Risks: narrow scope; despite file header mentioning abs, it covers several related mnemonics.
- Study notes: a good example of a minimal macro-driven opcode/type sweep.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-modified-immediate.s`
- Purpose: positive test for AdvSIMD modified-immediate integer forms other than `movi`/`fmov`.
- Important symbols/configuration: covers `orr`, `mvni`, and `bic` with lane sizes `.4h`, `.8h`, `.2s`, `.4s`, shifts `lsl` and `msl`, and immediate edge values `0`, `31`, `255`.
- Dependencies: immediate encoding rules for AdvSIMD modified-immediate class.
- Integration role: verifies assembler acceptance and immediate-form selection across legal shift placements.
- Risks: comments note that related instructions are tested elsewhere, so this file is partial by design.
- Study notes: useful for seeing which shift amounts are legal for each shape.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mov-bad.s`
- Purpose: focused negative test for an invalid AdvSIMD/GPR move form.
- Important symbols/configuration: single line `mov x0, v0.D[0]`.
- Dependencies: alias/parser rejection for lane-move syntax.
- Integration role: ensures the assembler does not accept an incorrect case/shape alias.
- Risks: extremely narrow; value comes from pinning one known-bad spelling.
- Study notes: likely checks case-sensitive element suffix handling or unsupported alias form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mul-element.s`
- Purpose: large positive test for AdvSIMD element-indexed multiply, multiply-accumulate, widening, saturating, and rounding variants.
- Important symbols/configuration: enumerates `smlal`, `smlal2`, `sqdmlal`, `smlsl`, `mul`, `smull`, `sqdmull`, `sqdmulh`, `sqrdmulh`, `mla`, `umlal`, `mls`, `umlsl`, `umull`, etc., across lane sizes, register extremes, and index extremes.
- Dependencies: parser rules for vector-by-element forms and lane index limits.
- Integration role: one of the heavier operand-space regression files for indexed multiply families.
- Risks: sheer size makes pinpointing intended coverage harder; no comments divide subfamilies beyond opcode blocks.
- Study notes: observe `*2` widening-high-half variants and how valid index ranges differ for `h` vs `s` source elements.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-permute.s`
- Purpose: positive test for AdvSIMD permute/shuffle/table-lookup instructions.
- Important symbols/configuration: covers `ext`, `uzp1/2`, `trn1/2`, `zip1/2`, `tbl`, `tbx` across legal lane shapes and vector-list sizes 1..4.
- Dependencies: parser for permute instructions, vector tuples, and immediate ranges for `ext`.
- Integration role: broad regression set for structural permute encodings and table lookup tuple syntax.
- Risks: no negative tuple-structure cases here; table operations can be difficult to debug if failures stem from tuple parsing.
- Study notes: `tbl`/`tbx` sections are especially useful for tuple-operand syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-doubling-mul.s`
- Purpose: positive test for scalar saturating doubling multiply families and scalar-by-element indexed forms.
- Important symbols/configuration: covers register-register and vector-element forms for `sqdmlal`, `sqdmlsl`, `sqdmull`, `sqdmulh`, `sqrdmulh` over `h`/`s`/`d` destinations and legal element indices.
- Dependencies: scalar AdvSIMD parser and lane-index validation.
- Integration role: complements vector multiply-element coverage with scalar encodings.
- Risks: no explicit illegal forms, so boundary rejection is left elsewhere.
- Study notes: the split between plain scalar operands and `vN.h[idx]` / `vN.s[idx]` forms is the main thing being exercised.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-shift-immediate.s`
- Purpose: positive test for scalar AdvSIMD shift-immediate, narrowing, saturating, and rounding shift instructions.
- Important symbols/configuration: covers `sshr`, `ssra`, `srshr`, `srsra`, `shl`, `sqshl`, `sqshrn`, `sqrshrn`, `ushr`, `usra`, `urshr`, `ursra`, `sri`, `sli`, `sqshlu`, `uqshl`, `sqshrun`, `u[q]rshrn`, etc., with boundary immediate values.
- Dependencies: immediate-range handling for scalar SIMD shifts and narrowing ops.
- Integration role: regression coverage for legal immediate endpoints like `#64`, `#63`, `#32`, `#1`.
- Risks: some immediates look like architectural maxima, so this file is sensitive to off-by-one bugs in operand validation.
- Study notes: the narrowing ops make the destination/source-width relationship explicit.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-three-same.s`
- Purpose: positive test for scalar three-same integer/logical/comparison AdvSIMD instructions.
- Important symbols/configuration: covers signed/unsigned saturating add/sub/shift, doubling multiply-high, compares, shifts, add/sub, and test-equal families across `b/h/s/d` as applicable.
- Dependencies: scalar AdvSIMD parser and opcode/type restrictions.
- Integration role: baseline scalar register-register coverage for a large instruction family.
- Risks: dense opcode list without grouping comments; some instructions only support subsets of element sizes, making regressions easy to miss.
- Study notes: compare signed vs unsigned opcode blocks to see shared operand structure with different mnemonic families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-two-reg-misc.s`
- Purpose: positive test for scalar two-register miscellaneous AdvSIMD ops.
- Important symbols/configuration: covers `suqadd`, `sqabs`, zero-comparisons (`cmgt/cmeq/cmlt/cmge/cmle` with `#0`), `abs`, `sqxtn`, `usqadd`, `sqneg`, `neg`, `sqxtun`, `uqxtn`, `fcvtxn`.
- Dependencies: scalar unary op parser, compare-with-zero aliases, and narrowing conversions.
- Integration role: complements the scalar three-same and shift tests with unary/misc forms.
- Risks: no comments on architectural feature gating for `fcvtxn`; harness must supply the right target mode if needed.
- Study notes: this file mixes integer saturation/narrowing and FP conversion miscellany, so reading by opcode family is clearer than top-to-bottom.
