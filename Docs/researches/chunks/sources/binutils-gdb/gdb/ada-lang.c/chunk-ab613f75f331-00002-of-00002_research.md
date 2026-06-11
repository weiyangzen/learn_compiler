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

