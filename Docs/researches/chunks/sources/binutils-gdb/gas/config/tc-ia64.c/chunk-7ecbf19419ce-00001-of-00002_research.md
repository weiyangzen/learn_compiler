## `sources/binutils-gdb/gas/config/tc-ia64.c` (chunk 1/2)

Purpose: IA-64 target backend for GNU `gas`. This visible half covers target initialization, option parsing, register/constant tables, section handling, instruction operand parsing/matching, bundle emission, unwind directive collection/encoding, and a large part of the dependency-violation (DV) checker.

Important symbols and configuration:
- Global target state lives in `md`, which tracks pseudo-op/register hashes, current predicate `qp`, tuning (`itanium1`/`itanium2`), bundling mode, unwind policy, slot queue, dynamic register sets, ELF flags, pointer size, DV state, and indirect-register symbols.
- `md_pseudo_table[]` and `pseudo_opcode[]` define IA-64-specific directives and non-dot pseudo instructions such as `.proc`, `.prologue`, `.save*`, `.spill*`, `.pred.rel*`, `.auto`/`.explicit`, `dataN`, `realN`, and cross-section `xdata*`/`xreal*`.
- Register spaces are modeled with `enum reg_symbol`, static name tables `ar[]`, `cr[]`, `indirect_reg[]`, and runtime declarations via `declare_register*`.
- Relocation pseudo-functions like `@gprel`, `@ltoff`, `@pcrel`, `@segrel`, `@iplt` are described by `pseudo_func[]`; `ia64_parse_name()` converts them into synthetic symbols / pseudo-fixups.
- Bundle scheduling uses `best_template[][][]`, `emit_one_bundle()`, `build_insn()`, and slot metadata in `md.slot[]`. Templates depend on `ia64_templ_desc`/opcode metadata from `opcode/ia64.h`.
- Unwind generation is a major subsystem: `unw_rec_list`, `unwind` global state, `output_*` record constructors, `process_one_record()`, `fixup_unw_records()`, `generate_unwind_image()`, `ia64_convert_frag()`.
- DV tracking uses `regdeps`, `qp_mutexes`, `qp_implies`, `gr_values`, and helpers like `specify_resource()`, `note_register_values()`, `insn_group_break()`, `instruction_serialization()`, and `data_serialization()`.

Dependencies:
- Core GAS/BFD internals: `as.h`, frags, fixups, symbols, section switching, `obj_elf_section`, `fix_new_exp`, `frag_var`, `frag_more`, `bfd_set_arch_mach`, ELF flags/types.
- Debug/unwind integration: `dwarf2dbg.h` for `.loc`/line mapping, `elf/ia64.h` for IA-64 ELF constants and unwind section types.
- Opcode metadata: `opcode/ia64.h` supplies operand descriptors, instruction types, dependency tables, and bundle templates; much of operand validation is driven from that data.
- Host/target feature switches: `TE_VMS`, `TE_HPUX`, `TE_AIX50` gate alternate section flags, relocations, target formats, and symbol cleanup behavior.

Integration role:
- Implements standard GAS MD hooks: `md_begin`, `ia64_init`, `md_parse_option`, `md_show_usage`, `ia64_after_parse_args`, `ia64_target_format`, `ia64_md_finish`, `ia64_start_line`, `ia64_unrecognized_line`, `ia64_frob_label`, `ia64_flush_pending_output`, `ia64_optimize_expr`, `ia64_parse_name`, `ia64_estimate_size_before_relax`, `ia64_convert_frag`.
- Bridges parsed assembly into final IA-64 bundles plus relocations, and synthesizes ABI-visible unwind sections `.IA_64.unwind` / `.IA_64.unwind_info`.
- Also performs target-side semantic validation beyond syntax: preserved-register restrictions in unwind directives, bundle/template placement checks, operand range checks, and optional automatic stop/serialization insertion for DV avoidance.

Risks and tricky areas:
- Extremely stateful design: many behaviors depend on mutable globals (`md`, `unwind`, `regdeps`, `qp_*`), so ordering bugs are plausible.
- Label/tag addresses are deferred until bundle packing; `ia64_flush_insns()` and `emit_one_bundle()` must keep DWARF labels, tags, and fixups synchronized with slot positions.
- Unwind records depend on frag-relative slot accounting (`slot_index()`), section continuity, and pre/post-relax estimates; comments explicitly note section switching in code is unsupported.
- Operand matching mixes constant folding, symbolic relocations, pseudo-fixups, and delayed evaluation; errors can depend on which opcode variant matched farthest.
- Manual bundling, stop-bit insertion, and auto DV repair interact in nontrivial ways; warnings show the backend may silently switch templates or emit `srlz.*`.
- Many target quirks are hard-coded by name checks (`strcmp`/`startswith`) for branch classes, predicate operations, and register-value inference, which is brittle.
- This chunk ends mid-`check_dependencies()`, so the full conflict-resolution loop and later parser/emitter logic are not visible here.

Study notes:
- Best reading order from this chunk: `md_begin()` -> directive tables -> `parse_operands()/operand_match()` -> `build_insn()/emit_one_bundle()` -> unwind record pipeline -> DV state machine.
- The unwind subsystem is mostly self-contained and worth tracing separately: directives build `unw_rec_list`, fixup computes slot-relative fields, conversion emits encoded bytes into a machine-dependent frag.
- The DV checker is data-driven by opcode dependency tables, but resource-specific handling is hand-written in `specify_resource()`; that function is the key to understanding hazard detection fidelity and blind spots.
