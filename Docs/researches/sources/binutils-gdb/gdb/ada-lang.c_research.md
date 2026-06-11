# Research: sources/binutils-gdb/gdb/ada-lang.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/ada-lang.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/ada-lang.c/chunk-ab613f75f331-00001-of-00002_research.md` |
| 2 | 262144-428612 | `Docs/researches/chunks/sources/binutils-gdb/gdb/ada-lang.c/chunk-ab613f75f331-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ab613f75f331-00001-of-00002`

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

### Chunk 2: `chunk-ab613f75f331-00002-of-00002`

## `sources/binutils-gdb/gdb/ada-lang.c`

This chunk is the core of GDB’s Ada runtime semantics layer. It implements Ada-specific expression evaluation (`'POS`, `'VAL`, `'Enum_Rep`, `'Enum_Val`, `'First`, `'Last`, `'Length`, `'Size`, slicing, aggregates, calls, dereference, concatenation), dynamic-type “fixing”/unwrapping for GNAT encodings, Ada exception catchpoints, Ada symbol matching/completion, and the `ada_language` registration plus `set/show/catch/info` command wiring.

**Important symbols and configuration**
- Attribute helpers: `pos_atr`, `val_atr`, `ada_pos_atr`, `ada_val_atr`, `ada_atr_enum_rep`, `ada_atr_enum_val`, `ada_atr_tag`, `ada_abs`, `ada_mult_binop`, `ada_binop_minmax`, `ada_binop_exp`.
- Dynamic/fixed-type handling: `ada_is_aligner_type`, `ada_get_base_type`, `ada_aligned_type`, `ada_aligned_value_addr`, `find_base_type`, `unwrap_value`, `to_fixed_range_type`, `ada_is_modular_type`, `ada_modular_bound`.
- Assignment and aggregates: `coerce_for_assign`, `ada_promote_array_of_integrals`, `aggregate_assigner`, `ada_aggregate_operation`, `ada_positional_component`, `ada_choices_component`, `ada_others_component`, `ada_assign_operation`.
- Expression node evaluators in `namespace expr`: `ada_funcall_operation`, `ada_structop_operation`, `ada_unop_ind_operation`, `ada_binop_equal_operation`, `ada_ternop_slice_operation`, `ada_unop_atr_operation`, `ada_var_value_operation`, `ada_char_operation`, `ada_string_operation`, `ada_concat_operation`.
- Exception support: `exception_support_info`, `ada_exception_support_info_sniffer`, `ada_catchpoint`, `ada_exception_sal`, `create_ada_exception_catchpoint`, `ada_exceptions_list`.
- User-visible knobs/commands: `trust_pad_over_xvs`, `print-signatures`, `source-charset`, `catch exception`, `catch handlers`, `catch assert`, `info exceptions`.

**Dependencies and integration role**
- Deeply coupled to GDB internals: `value`, `type`, `expression`, symbol/block lookup, breakpoint infrastructure, frame selection, agent expressions, observers, and architecture/builtin-type APIs.
- GNAT-specific integration is central: the code explicitly handles compiler encodings like `___XVS`, `___XVE`, `___XD`, PAD/aligner wrappers, runtime entrypoints such as `__gnat_debug_raise_exception`, `__gnat_unhandled_exception`, and symbol mangling/decoding rules.
- The `ada_language` class plugs these behaviors into GDB’s language vtable: printing, parsing, symbol lookup/completion, primitive type registration, watch expressions, array/string coercion, and varobj support.

**Key behaviors in this chunk**
- Ada evaluation is intentionally different from generic GDB evaluation for signed `div`/`rem`, array equality, array slicing, dereference of GNAT fat pointers/descriptors, and preserving Ada type semantics around casts and aggregates.
- Dynamic objects are “fixed” lazily: wrappers are removed with `unwrap_value`, but comments stress that arrays should usually keep unfixed element types until an element is actually referenced.
- Aggregate assignment tracks covered index intervals via `aggregate_assigner::add_interval`; `'others` fills holes, named associations can resolve enum-literal names, and delta aggregates reject `'others`.
- Catchpoints are runtime-symbol based and per-program-space; specific-exception filtering is compiled into internal condition expressions and reparsed when locations change.

**Risks / sharp edges**
- Many paths depend on incomplete or compiler-version-sensitive debug info; failures often degrade to warnings, heuristics, or fallback behavior.
- Array equality is a raw `memcmp`, explicitly noted as incorrect for padding/undefined bits or user-defined equality.
- Exception support depends on runtime debug symbols; stripped runtimes can make catchpoints unavailable or reduce exception-name fidelity.
- Several operations force `EVAL_NORMAL` even during type-oriented flows for tagged/dynamic types, which is semantically necessary but increases complexity and side-effect sensitivity.
- `aggregate_assigner::add_interval` mutates a flat interval vector with manual copying/resizing; this is compact but brittle and worth careful review if bugs appear in aggregate coverage.
- Agent-expression generation rejects aligner and dynamic types, so Ada support is intentionally narrower there than in normal evaluation.

**Study notes**
- The large embedded comment block is essential: it explains the “fixed vs dynamic type” model that the surrounding code implements.
- If tracing Ada value bugs, start with `unwrap_value`, `ada_to_fixed_value`, `ada_coerce_to_simple_array`, and the `expr::...::evaluate` nodes that introduce coercions.
- For debugger command behavior, the practical entrypoints are `ada_catchpoint`, `ada_exceptions_list`, and `INIT_GDB_FILE (ada_language)`.
