## `sources/binutils-gdb/gdb/dwarf2/read.c`

This chunk is part of GDB’s DWARF reader core. It handles name normalization, DIE reference chasing across CUs/TUs/DWO files, location/constant/type fetch helpers, macro section selection, CU cache aging, and some per-CU metadata initialization. It sits on the hot path between raw DWARF attributes and higher-level GDB symbols/types.

Purpose:
- Resolve DWARF names into GDB-stable identifiers across languages (`dwarf2_name`, `dwarf2_canonicalize_name`, `typename_concat`, `unnamed_template_tag_name`).
- Follow DIE references by CU-relative offset, section offset, or type signature (`follow_die_ref`, `follow_die_sig`, `follow_die_offset`, `follow_die_ref_or_sig`).
- Materialize location expressions, constant bytes, and types for a DIE (`dwarf2_fetch_die_loc_*`, `dwarf2_fetch_constant_bytes`, `dwarf2_fetch_die_type_sect_off`, `get_signatured_type`).
- Load and cache CUs/type units, including split DWARF and foreign type-unit recovery (`fill_in_sig_entry_from_*`, `load_full_type_unit`, `ensure_loaded_type_unit`, `dwarf2_per_objfile::{get_cu,set_cu,age_comp_units}`).
- Configure DWARF maintenance/debug commands during init (`INIT_GDB_FILE`).

Important symbols/configuration:
- `dwarf2_name` is the main DIE-name accessor. It special-cases namespaces, template params, anonymous aggregates, and fallback demangling via linkage name. It deliberately avoids canonicalization for members/enumerators/CU names.
- `typename_concat` is language-sensitive name assembly: D uses `.`, Ada `__`, C++ `::`, and Fortran physical names get `__<prefix>_MOD_<suffix>`.
- `follow_die_offset` is the central cross-unit resolver. It detects in-CU vs external references, finds the containing unit, forces it loaded, and queues dependency tracking via `maybe_queue_comp_unit`.
- `dwarf2_fetch_die_loc_sect_off` resolves `DW_AT_location` either as a direct block/expression or via loclists, with extra recovery for abstract origins using `abstract_to_concrete` and PC range filtering.
- `dwarf2_fetch_constant_bytes` converts `DW_AT_const_value` to target-ordered bytes, handling addresses, strings, raw blocks, and numeric forms.
- `decode_locdesc` is a small evaluator for simple DWARF location expressions; it supports only a subset of ops and returns `false` on anything more complex.
- Cache control is user-visible through `maintenance set dwarf max-cache-age`, `maintenance set dwarf synchronous`, and debug knobs like `set debug dwarf-read`.

Dependencies visible in this chunk:
- Strong dependence on DWARF attribute/form helpers: `dwarf2_attr`, `dw2_linkage_name_attr`, `follow_die_ref`, `follow_die_sig`, `read_type_die`, `die_type`, `var_decl_name`.
- Language-aware normalization pulls in demangling/canonicalization helpers such as `cp_canonicalize_string`, `c_canonicalize_name`, `gdb_demangle`, and language enums.
- Split-DWARF/type-unit support relies on `dwo_file`, `dwo_unit`, `signatured_type`, `cutu_reader`, and per-BFD section registries.
- Section-backed data access uses `dwarf2_section_info`, `.read()`, section buffers/sizes, endian helpers, and LEB128/address decoders.
- Symbol/type integration uses `symbol`, computed-location registrations, `dynamic_prop`, and `die_type_hash`.

Integration role:
- This code is glue between on-disk DWARF and GDB’s in-memory symbol/type model.
- It is responsible for preserving producer/language quirks so later symbol lookup and expression evaluation behave correctly.
- The signature/type-unit logic is especially important for split DWARF, `.debug_types`, and `.debug_names` foreign units.
- `dwarf2_symbol_mark_computed` bridges raw location attrs into computed symbol implementations registered at init time.
- `prepare_one_comp_unit` seeds CU language/unit-type metadata early, which influences later parsing and naming behavior.

Risks and edge cases:
- Many paths hard-error on malformed or missing DWARF; this is correct for debugger integrity but can make producer quirks user-visible.
- `decode_locdesc` is intentionally partial; unsupported ops silently downgrade to `false`, so callers must not assume full DWARF expression coverage.
- `dwarf2_symbol_mark_computed` notes that block-backed expressions point into persistent info buffers rather than copied storage; lifetime assumptions matter.
- Cross-unit resolution depends on section ordering/length metadata. `dwarf2_find_containing_unit` compensates when unit lengths are initially unknown, but stale sorting or incomplete metadata would be dangerous.
- Cache eviction in `age_comp_units` asserts no expansion queue is active; violating that invariant would risk freeing DIE storage still referenced by queued work.
- Name handling is language- and producer-specific; anonymous/unnamed cases and linkage-name fallback are a source of subtle regressions.

Study notes:
- Follow the reference-resolution chain first: `follow_die_ref_or_sig` -> `follow_die_ref` / `follow_die_sig` -> `follow_die_offset` / `follow_die_sig_1`.
- Then study materialization helpers: locations, constants, and types each have a dedicated fetch path with slightly different error and caching behavior.
- The split-DWARF foreign type-unit handling is a key advanced area: note the two recovery strategies, from hint CU and from current referencing CU’s DWO file.
- The self-test here only covers unit lookup ordering by section/offset, not the heavier reference/type-loading logic.
