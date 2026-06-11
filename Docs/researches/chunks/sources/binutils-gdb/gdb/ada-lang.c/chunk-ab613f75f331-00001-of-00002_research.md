## `sources/binutils-gdb/gdb/ada-lang.c`

Purpose: this chunk is the core of GDB’s Ada language runtime/type support layer. It translates GNAT-specific debug encodings into normal GDB types/values, resolves Ada symbol names and overloads, handles Ada array descriptors and packed arrays, interprets tagged/dynamic records, and bridges Ada semantics into generic GDB expression, printing, and symbol APIs.

Important symbols and configuration:
- `ada_source_charset`, `ada_utf8`, `ada_case_fold[]`: drive Ada-specific identifier folding/encoding, including GNAT’s unusual Unicode case rules.
- `warning_limit`, `warnings_issued`, `lim_warning(...)`: throttle repeated evaluation-time warnings.
- `ada_inferior_data`, `get_ada_inferior_data`, `ada_inferior_exit`: inferior-scoped cache for tagged-type decoding (`tsd_type`) and exception support metadata.
- `cache_entry`, `cache_entry_set`, `get_ada_pspace_data`, `ada_clear_symbol_cache`: program-space symbol lookup cache keyed by encoded name + domain.
- `ada_opname_table[]`: maps Ada operator spellings to GNAT encodings and GDB opcodes.
- `print_signatures`, maintenance command hooks, `ada_ignore_descriptive_types_p`: module-level behavior toggles affecting output and type decoding.

Major implementation areas visible in this chunk:
- Name encoding/decoding: `ada_encode`, `ada_decode`, `ada_fold_name`, `ada_decode_symbol`, wildcard helpers, compiler-suffix stripping. This is central to making user-facing Ada names match GNAT-produced linkage names.
- Symbol lookup/resolution: `ada_lookup_symbol_list*`, `ada_lookup_symbol`, `standard_lookup`, `user_select_syms`, `ada_resolve_function`, `ada_resolve_variable`, enum disambiguation, renaming filtering, and cache integration.
- Arrays: detects Ada simple arrays vs fat/thin descriptors (`categorize_pointer`, `desc_*`, `ada_is_array_descriptor_type`), reconstructs bounded GDB array types (`ada_type_of_array`), and supports slices/subscripts.
- Packed arrays/fields: `decode_constrained_packed_array*`, `value_subscript_packed`, `ada_unpack_from_contents`, `ada_value_primitive_packed_val`, `ada_value_assign`; these preserve bit-level layout and assignment behavior.
- Tagged/dynamic records: tag extraction (`ada_value_tag`, `ada_tag_name`, `ada_tag_value_at_base_address`), parent/wrapper/variant handling, and dynamic-to-fixed type conversion (`ada_to_fixed_type*`, `template_to_fixed_record_type`, `to_fixed_variant_branch_type`).
- Field access/ref coercion: `ada_value_struct_elt`, `find_struct_field`, `ada_search_struct_field`, `ada_check_typedef`, `ada_value_ind`, `ada_coerce_ref`.

Dependencies and integration role:
- Heavily integrated with GDB core type/value/symbol machinery: `struct type`, `struct value`, symbol/block APIs, `lookup_*`, `value_*`, `type_print`, target memory reads/writes, dynamic type resolution, and program-space/inferior registries.
- Depends on GNAT naming/debug conventions such as suffixes like `___XA`, `___XVE`, `___XVU`, `___XVN`, `___XP`, `___XR`, `___XVZ`; this file is effectively the adapter between those encodings and generic debugger behavior.
- Uses charset conversion and Unicode tables to keep source-level Ada identifier behavior consistent across host/source encodings.
- Hooks into CLI/UI behavior via overload menus, completion matching, styled output, and warning/error reporting.

Risks and fragile areas:
- Many heuristics rely on exact GNAT-generated suffix/name schemes; compiler/debug-info drift can silently degrade decoding or symbol resolution.
- Dynamic type fixing is stateful and subtle: wrong addresses, missing discriminants, or unresolved tags can produce incorrect fixed layouts or fallback approximations.
- Packed-field logic is bit/endianness sensitive and manually manipulates offsets; this is a high-regression area for exotic targets.
- Symbol cache correctness depends on avoiding context-sensitive/local results; the code is careful, but stale or overbroad caching would be hard to diagnose.
- Several paths explicitly tolerate malformed debug info and degraded cases, which improves robustness but can hide precision loss.
- This chunk ends mid-function at `ada_to_fixed_value`, so final value-normalization flow is only partially visible here.

Study notes:
- Read this file by subsystem, not top-to-bottom: name handling, symbol lookup, array descriptors, packed data, tagged types, dynamic records.
- The key conceptual split is “GNAT-encoded debug representation” vs “fixed/decoded GDB representation”; functions named `decode_*`, `desc_*`, `to_fixed_*`, and `ada_coerce_*` are the conversion spine.
- Track when typedef layers are intentionally preserved: for Ada, typedefs sometimes encode semantic distinctions such as access-to-unconstrained-array vs array descriptor.
- The symbol-resolution path is not just lookup; it also performs overload filtering, enum collapsing, renaming cleanup, and user interaction for ambiguity.
