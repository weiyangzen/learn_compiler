# Research: sources/gcc/gcc/btfout.cc

## Purpose
`btfout.cc` emits GCC's `.BTF` debug section. It translates type and symbol information already captured in GCC's CTF container into BPF Type Format records, synthesizes BTF-only records such as `BTF_KIND_FUNC`, `BTF_KIND_VAR`, and `BTF_KIND_DATASEC`, supports optional pruning of unused types, and finally serializes the resulting records and string tables to assembly output.

## Important APIs/data structures
- `btf_datasec_entry` and `btf_datasec_t`: internal representations for `BTF_KIND_DATASEC` records and their per-symbol entries.
- Global state:
  `datasecs`, `funcs`, `func_map`, `btf_used_types`, `fixups`, `forwards`, `max_translated_id`, `btf_info_section`, and `btf_info_section_label`.
- Type classification helpers:
  `get_btf_kind`, `btf_dtd_kind`, `btf_emit_type_p`, `btf_fwd_to_enum_p`, and `btf_calc_num_vbytes`.
- Emission helpers:
  `btf_asm_type_ref`, `btf_asm_type`, `btf_asm_array`, `btf_asm_varent`, `btf_asm_sou_member`, `btf_asm_enum_const`, `btf_asm_func_arg`, `btf_asm_func_type`, `btf_asm_datasec_entry`, and `btf_asm_datasec_type`.
- Pipeline entry points:
  `btf_early_finish`, `btf_finish`, `btf_output`, `btf_finalize`, and `traverse_btf_func_types`.
- Core GCC/CTF objects used throughout:
  `ctf_container_ref`, `ctf_dtdef_ref`, `ctf_dvdef_ref`, `ctf_dmdef_t`, `ctf_func_arg_t`, `cgraph_node`, `varpool_node`, and `dw_die_ref`.

## Control flow
`btf_early_finish()` is the first major phase. It gets the translation-unit CTF container, allocates `funcs` and `func_map`, patches a DWARF gap for `const void` variables in `btf_add_const_void()`, synthesizes `BTF_KIND_FUNC` records in `btf_add_func_records()`, and resets the container's type and variable counts to prepare for BTF-specific accounting. When `debug_prune_btf` is enabled, it also clears and reinitializes the main string table and creates state for reachability-based pruning.

`btf_finish()` is the late phase. It initializes the `.BTF` section, gathers `BTF_KIND_VAR` records with `btf_add_vars()`, then chooses one of two type-collection paths:
- `btf_collect_pruned_types()` computes the reachable type set from global variables and function signatures, applies pointer-to-struct/union fixups, and creates synthetic forward declarations when pruning would otherwise force deep pointee expansion.
- `btf_collect_translated_types()` keeps all representable translated CTF types, compacts IDs by skipping unrepresentable or redundant entries, and records final counts.

After type collection, `btf_finish()` adds late function datasec entries, assigns IDs in a fixed order (`btf_assign_var_ids()`, `btf_assign_func_ids()`, optional `btf_assign_tag_ids()`, `btf_assign_datasec_ids()`), emits everything through `btf_output()`, and either finalizes immediately or delays cleanup when BPF CO-RE support still needs the data.

`btf_output()` serializes in this order: header, regular types, variable records, synthetic function records, non-pruned tags, datasec records, then concatenated string tables. Record bodies are emitted by `output_asm_btf_type()` and `output_asm_btf_vlen_bytes()`, which dispatch on BTF kind to the specialized assembly helpers.

## Dependencies
- GCC backend and debug infrastructure headers: `output.h`, `dwarf2asm.h`, `debug.h`, `dwarf2out.h`, `varasm.h`, `cgraph.h`, `target.h`, `tm_p.h`.
- CTF container/types support from `ctfc.h`.
- Attribute lookup support from `stringpool.h` and `attribs.h`.
- GCC section and symbol categorization helpers such as `get_section()`, `categorize_decl_for_section()`, `lookup_decl_die()`, `FOR_EACH_FUNCTION`, and `FOR_EACH_VARIABLE`.
- Assembly output APIs such as `dw2_asm_output_data`, `dw2_asm_output_offset`, and `dw2_asm_output_nstring`.

## Integration points
- Consumes the translation-unit CTF container via `ctf_get_tu_ctfc()`, so it sits downstream of DWARF-to-CTF translation.
- Cooperates with DWARF emission timing: comments explicitly note that CTF must be emitted before BTF mutates the shared container.
- Interacts with the BPF backend through `btf_mark_type_used()` and CO-RE-related delayed finalization logic.
- Uses `lookup_attribute("kernel_helper", ...)` to suppress synthetic function records for kernel helpers.
- Exposes `traverse_btf_func_types()` so later code can inspect synthesized `BTF_KIND_FUNC` records.

## Risks
- The file mutates shared CTF structures destructively after `btf_early_finish()`. Any caller assuming the original CTF layout still exists after that point would be wrong.
- Pruning depends on subtle reachability and fixup rules, especially for pointers to large structs/unions and `.maps`-section BPF map definitions. Regressions here could either bloat output or prune required types.
- Several compatibility workarounds are encoded in comments and logic, including forward-declared enums, `const void` variables, and bitfield representability limits. These are fragile because they bridge mismatches between DWARF, CTF, and de facto BTF consumer behavior.
- Datasec sizing and offsets are deliberately left partial at compile time and expected to be fixed by loaders such as `libbpf`, so producer/consumer expectations must stay aligned.

## Test/build signals
- The file is compiled as normal GCC C++ source and includes generated GC metadata via `gt-btfout.h`, which signals it participates in GCC's garbage-collected allocation model.
- Multiple comments reference concrete regressions or bug IDs (`PR debug/111735`, `PR debug/112656`, `PR112849`, `PR105089`), indicating this file has historically accumulated behavior-preserving fixes around edge cases.
- Assertions and `gcc_unreachable()` calls provide strong invariants for build/test coverage: no unrepresentable kinds should reach emission, `BTF_KIND_VAR` and `BTF_KIND_DATASEC` should not pass through generic type-vlen emission, and assigned IDs must remain within `BTF_MAX_TYPE`.
