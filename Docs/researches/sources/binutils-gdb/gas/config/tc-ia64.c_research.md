# Research: sources/binutils-gdb/gas/config/tc-ia64.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/tc-ia64.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-ia64.c/chunk-7ecbf19419ce-00001-of-00002_research.md` |
| 2 | 262144-304918 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-ia64.c/chunk-7ecbf19419ce-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7ecbf19419ce-00001-of-00002`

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

### Chunk 2: `chunk-7ecbf19419ce-00002-of-00002`

## `sources/binutils-gdb/gas/config/tc-ia64.c` (chunk 2/2)

**Purpose**
This chunk is the back half of the IA-64 GAS target backend. It covers three main areas visible here: dependency-violation tracking during assembly, instruction parsing/emission for one source line, and target-specific fixup/relocation/alignment/object-file hooks.

**Important symbols and configuration**
- `mark_resources`, `update_dependencies`, `check_dv`: maintain IA-64 dependency-violation state. They register resource usage from opcode dependency tables, clear state on serialization/branch boundaries, and suppress some false positives using predicate-path tracking (`qp_implies`, `md.path`, `CURR_SLOT.qp_regno`).
- Tail of dependency checking logic: emits warnings in `md.explicit_mode`, or silently drops conflicting marked resources otherwise. `md.debug_dv` enables verbose stderr tracing.
- `md_assemble`: the main per-instruction frontend. It:
  - resolves pseudo-ops via `md.pseudo_hash`
  - finds/parses an opcode with `ia64_find_opcode` / `parse_operands`
  - rewrites dynamic ops (`add` -> `addl`/`adds`, `mov` -> `mov.i`/`mov.m`) based on operand shape
  - enforces unit/predicate restrictions (`IA64_OPCODE_NO_PRED`, `hint.b` policy in `md.hint_b`)
  - records source/debug/unwind state
  - runs dependency checking if `md.detect_dv`
  - manages bundle/group boundaries with `emit_one_bundle()` and `insn_group_break()`
- `md_operand`: adds IA-64-specific `[reg]` parsing for index operands, requiring a general register.
- Fixup/relocation pipeline:
  - `ia64_fix_adjustable`, `ia64_force_relocation`, `ia64_pcrel_from_section`
  - `ia64_cons_fix_new`: chooses relocation codes by width, endianness, ABI mode, and pseudo-reloc markers
  - `ia64_gen_real_reloc_type`: large mapping table from pseudo relocation functions (`@fptr`, `@gprel`, `@pcrel`, TLS forms, etc.) to concrete BFD IA-64 relocations
  - `ia64_validate_fix`: rejects addends on `@fptr()` relocs
  - `fix_insn`, `md_apply_fix`, `tc_gen_reloc`: patch encoded instruction bundles or emit external relocs
- Data/layout hooks:
  - `md_atof`: IA-64 float constant encoding, including padded `'X'` format
  - `ia64_md_do_align`, `ia64_handle_align`: flush pending instructions and fill code alignment frags with IA-64 NOP bundles, optionally forcing a stop bit
  - `ia64_float_to_chars_bigendian` / `_littleendian`
  - `ia64_elf_section_change_hook`, `ia64_check_label`
- Alias handling:
  - `dot_alias`, `do_alias`, `ia64_adjust_symtab`
  - `do_secalias`, `ia64_frob_file`
  These defer renaming symbols/sections until object-file writeout.
- `TE_VMS` block: VMS-only `.note` / display-name metadata generation via `ia64_vms_note`.

**Dependencies**
- Heavy coupling to GAS/BFD internals: `fixS`, `fragS`, `symbolS`, `arelent`, `bfd_reloc_code_real_type`, section APIs, hash tables, diagnostics.
- Opcode/dependency metadata comes from external IA-64 tables and helpers visible only by interface here: `ia64_find_opcode`, `get_next_opcode`, `elf64_ia64_operands`, `ia64_find_dependency`, `specify_resource`, `mark_resource`, `instruction_serialization`, `data_serialization`.
- Uses global assembler state extensively: `md`, `CURR_SLOT`, `regdeps`, `unwind`, `align_frag`, `target_big_endian`.

**Integration role**
- This is the assembler backend’s central execution path after parsing: it turns mnemonic + operands into IA-64 bundle state, validates architectural hazards, records unwind/debug metadata, chooses relocation semantics, and finally patches or describes object-file relocations in a BFD-compatible form.
- The alias and VMS hooks show this file also participates late in file emission, not just instruction parsing.

**Risks**
- The dependency checker is stateful and path-sensitive; comments already acknowledge restart-heavy logic and intentional heuristics to avoid false warnings. That makes regressions likely around predication and conditional branches.
- `md_assemble` contains opcode rewriting by string comparison and operand inspection; backend correctness depends on name conventions like `"mov.i"` and `".call"`.
- `fix_insn` manually decodes/re-encodes 128-bit bundles using slot arithmetic and bit slicing. Off-by-one or relocation-kind mistakes here would silently corrupt instructions.
- Relocation selection is table-driven but spread across many switch arms; unsupported combinations currently warn in some cases instead of hard-failing.
- Alignment handling notes a known FIXME when adding a stop bit around `.align 16` plus certain instruction layouts.

**Study notes**
- Read this chunk as three pipelines:
  1. `md_assemble` for source-line to bundle-state flow
  2. `check_dv` for hazard bookkeeping
  3. `ia64_cons_fix_new` -> `ia64_gen_real_reloc_type` -> `md_apply_fix`/`tc_gen_reloc` for relocation lowering
- The most ABI-relevant code here is the pseudo-reloc mapping and instruction patching logic.
- The most architecture-specific logic is predicate-aware dependency suppression and bundle/slot encoding.
