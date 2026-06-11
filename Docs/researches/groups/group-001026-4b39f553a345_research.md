## `sources/bpf-next/drivers/acpi/acpica/nsrepair2.c`
- Purpose: per-predefined-name return-object repair layer for ACPICA namespace evaluation. `acpi_ns_complex_repairs()` dispatches to name-specific fixups after earlier validation fails or needs normalization.
- Important symbols: `acpi_repair_info`, `acpi_ns_repairable_names[]`, repair handlers for `_ALR/_CID/_CST/_FDE/_GTM/_HID/_PRT/_PSS/_TSS`, generic helpers `acpi_ns_check_sorted_list()`, `acpi_ns_sort_list()`, `acpi_ns_remove_element()`. `ACPI_FDE_*` constants define the byte-to-DWORD buffer expansion contract.
- Dependencies/integration: consumes `struct acpi_evaluate_info`, `struct acpi_namespace_node`, and `union acpi_operand_object`; uses namespace lookup (`acpi_ns_get_node`), object constructors/destructors (`acpi_ut_create_*`, `acpi_ut_remove_reference`), and ACPICA warning/debug macros. This sits between method evaluation and higher-level consumers, repairing firmware quirks without changing callers.
- Risks: heavy reliance on exact package layouts and integer positions; malformed packages can return operand/package-limit errors. `_CID` package repair preserves original element refcount manually, and `_CST` element removal adjusts package count in-place, so ownership assumptions are delicate. `_PRT` swaps fields purely by type check on element 3, which is intentionally heuristic.
- Study notes: this file encodes firmware-compat policy more than generic validation. The core pattern is “validate sorted/package shape, mutate returned object, set `ACPI_OBJECT_REPAIRED`”.

## `sources/bpf-next/drivers/acpi/acpica/nssearch.c`
- Purpose: namespace name lookup and optional insertion. It implements single-scope search, parent-scope search per ACPI rules, and search-or-create behavior for namespace loading.
- Important symbols: `acpi_ns_search_one_scope()`, `acpi_ns_search_parent_tree()`, `acpi_ns_search_and_enter()`. Flags drive behavior: `ACPI_NS_OVERRIDE_IF_FOUND`, `ACPI_NS_ERROR_IF_FOUND`, `ACPI_NS_SEARCH_PARENT`, `ACPI_NS_TEMPORARY`.
- Dependencies/integration: uses namespace node child/peer lists directly, `acpi_ns_local()` to decide whether upward search is legal, `acpi_ut_repair_name()` for invalid names, and node lifecycle helpers (`acpi_ns_create_node`, `acpi_ns_install_node`, `acpi_ns_delete_children`, `acpi_ns_remove_node`). This is core infrastructure for both table load passes and execute-time lookup.
- Risks: search is explicitly linear over siblings; acceptable by design, but correctness depends on child/peer links staying consistent. Override mode can either detach object state or remove the node entirely depending on `acpi_gbl_runtime_namespace_override`, so caller expectations about node identity matter.
- Study notes: the file separates “where to search” from “whether to create”, and treats execute mode as lookup-only. Type checking is deferred after existence checks in parent search.

## `sources/bpf-next/drivers/acpi/acpica/nsutils.c`
- Purpose: namespace utility layer for pathname handling, node validation, namespace teardown, and locked/unlocked path lookup.
- Important symbols: name conversion pipeline `acpi_ns_get_internal_name_length()`, `acpi_ns_build_internal_name()`, `acpi_ns_internalize_name()`, `acpi_ns_externalize_name()`. Also `acpi_ns_validate_handle()`, `acpi_ns_get_node_unlocked()`, `acpi_ns_get_node()`, `acpi_ns_opens_scope()`, `acpi_ns_local()`.
- Dependencies/integration: depends on AML encoding constants (`AML_ROOT_PREFIX`, `AML_DUAL_NAME_PREFIX`, `AML_MULTI_NAME_PREFIX`) and global namespace metadata (`acpi_gbl_ns_properties`, `acpi_gbl_root_node`). Lookup bridges external ASL-style names into `acpi_ns_lookup()`.
- Risks: pathname conversion is strict about internal/external format consistency and returns `AE_BAD_PATHNAME` on malformed streams. Handle validation is pointer-type based, not opaque-ID based, so safety relies on descriptor tagging and unload discipline.
- Study notes: this file is the boundary between printable namespace paths and internal AML namestrings. `acpi_ns_get_node_unlocked()` shows the standard lookup path: external string -> internal name -> `acpi_ns_lookup()`.

## `sources/bpf-next/drivers/acpi/acpica/nswalk.c`
- Purpose: internal namespace tree walking utilities. Provides sibling iteration and a depth-first walker with optional descending/ascending callbacks.
- Important symbols: `acpi_ns_get_next_node()`, `acpi_ns_get_next_node_typed()`, `acpi_ns_walk_namespace()`. Flags of interest include `ACPI_NS_WALK_TEMP_NODES` and `ACPI_NS_WALK_UNLOCK`.
- Dependencies/integration: operates directly on namespace `child/peer/parent` links and cooperates with namespace mutex management via `acpi_ut_release_mutex/acquire_mutex` around callbacks. Higher-level public walking APIs wrap this function.
- Risks: callback reentrancy is intentionally supported by dropping the namespace mutex, so temporary nodes are skipped by default to avoid races with method-execution-created objects. Traversal state depends on `node_previously_visited`, so callback status codes (`AE_CTRL_DEPTH`, `AE_CTRL_TERMINATE`) materially affect tree coverage.
- Study notes: this is a modified depth-first traversal that can visit matching nodes on descent and ascent; the same primitive is reused for enumeration-style public APIs.

## `sources/bpf-next/drivers/acpi/acpica/nsxfeval.c`
- Purpose: public ACPI object evaluation interfaces. Converts external params to internal objects, evaluates namespace targets, converts internal return objects back to external `union acpi_object`.
- Important symbols: `acpi_evaluate_object_typed()`, `acpi_evaluate_object()`, private `acpi_ns_resolve_references()`. Exported symbols: `acpi_evaluate_object_typed`, `acpi_evaluate_object`, `acpi_walk_namespace`, `acpi_get_devices`, data attach/detach/get APIs.
- Dependencies/integration: bridges public handles/pathnames into `acpi_ns_evaluate()`, uses object copy helpers (`acpi_ut_copy_eobject_to_iobject`, `acpi_ut_copy_iobject_to_eobject`), buffer sizing/initialization helpers, and interpreter enter/exit for return-object cleanup. Device enumeration uses `_HID/_CID/_STA` helpers and the internal namespace walker.
- Risks: typed evaluation frees caller-allocated return storage only for the `ACPI_ALLOCATE_BUFFER` case on type mismatch. `acpi_ns_resolve_references()` only dereferences top-level `Index`/`RefOf` return objects, not nested package references. `acpi_get_devices()` prunes subtrees on `_STA` failures/non-present states, which affects discovery breadth.
- Study notes: this file is the main public API façade over namespace evaluation and walking. The device callback shows ACPICA’s policy of deferring `_STA` until HID/CID match when a specific HID filter is requested.

## `sources/bpf-next/drivers/acpi/acpica/nsxfname.c`
- Purpose: public namespace-oriented APIs for handle lookup, pathname retrieval, object info collection, and dynamic method installation.
- Important symbols: `acpi_get_handle()`, `acpi_get_name()`, `acpi_get_object_info()`, `acpi_install_method()`, plus helper `acpi_ns_copy_device_id()`.
- Dependencies/integration: `acpi_get_object_info()` combines namespace metadata with results of standard control methods (`_HID`, `_UID`, `_CID`, `_CLS`, `_ADR`, `_sx_w`, `_sx_d`). `acpi_install_method()` parses raw AML from a DSDT/SSDT table header using parser helpers (`acpi_ps_peek_opcode`, `acpi_ps_get_next_package_end`, `acpi_ps_get_next_namestring`) and installs/replaces a namespace method object.
- Risks: `acpi_get_object_info()` allocates a packed variable-size buffer and manually lays out CID arrays plus strings; size/accounting must stay exact. `acpi_install_method()` trusts the supplied table buffer to contain a single control method and only lightly validates AML structure before copying raw AML bytes into a method object.
- Study notes: this file is where namespace metadata gets enriched into user-facing `acpi_device_info`. Method installation is effectively a runtime patch path for AML methods.

## `sources/bpf-next/drivers/acpi/acpica/nsxfobj.c`
- Purpose: simple public object-handle queries: get object type, parent, and next child/peer of a given type.
- Important symbols: `acpi_get_type()`, `acpi_get_parent()`, `acpi_get_next_object()`.
- Dependencies/integration: all APIs validate handles via `acpi_ns_validate_handle()`, hold `ACPI_MTX_NAMESPACE`, and delegate iteration to `acpi_ns_get_next_node_typed()`.
- Risks: root-handle behavior is special-cased (`ACPI_TYPE_ANY` for type, `AE_NULL_ENTRY` for parent). `acpi_get_next_object()` ignores `parent` whenever `child` is non-null, so callers must track iteration state correctly.
- Study notes: this is a thin public wrapper layer over internal namespace primitives, with little policy beyond validation and locking.

## `sources/bpf-next/drivers/acpi/acpica/psargs.c`
- Purpose: AML parser argument decoder. It consumes raw AML bytes into parse objects, package lengths, namepaths, field descriptors, and variable argument lists.
- Important symbols: package/name helpers `acpi_ps_get_next_package_length()`, `acpi_ps_get_next_package_end()`, `acpi_ps_get_next_namestring()`, `acpi_ps_get_next_namepath()`, `acpi_ps_get_next_simple_arg()`, field parsing via `acpi_ps_get_next_field()` and `acpi_ps_free_field_list()`, top-level `acpi_ps_get_next_arg()`.
- Dependencies/integration: tightly coupled to parser state (`struct acpi_parse_state`, `struct acpi_walk_state`), namespace lookup (`acpi_ns_lookup`) for method-call detection, and parse object allocation/append helpers. AML grammar constants (`ARGP_*`, field opcodes, name prefixes) drive all control flow.
- Risks: many paths rely on raw pointer arithmetic against `parser_state->aml/pkg_end`; malformed AML can quickly shift parser position into recovery paths. Method-call detection rewinds AML for `SuperName`/`Target` cases, so parser-state correctness is subtle. Connection-field parsing special-cases embedded `Buffer` forms and manually decodes their literal lengths.
- Study notes: this file is central to ACPICA’s hand-written parser. The key idea is that names are not just syntax; they are looked up during parse to decide whether subsequent bytes belong to a method call.

## `sources/bpf-next/drivers/acpi/acpica/psloop.c`
- Purpose: main iterative AML parse loop. Builds parse trees, descends into complex arguments, invokes dispatcher callbacks, and contains parser-level recovery logic.
- Important symbols: `acpi_ps_get_arguments()` and `acpi_ps_parse_loop()`. Special opcode handling exists for deferred bodies (`Method`, `Buffer`, `Package`, `VariablePackage`, `Region`, `While`).
- Dependencies/integration: depends on parser helpers from `psargs`, object creation/completion from `psobject/psparse`, dispatcher callbacks, and control-state helpers such as `acpi_ds_get_predicate_value()`. It is the main engine used by `acpi_ps_parse_aml()`.
- Risks: multiple recovery branches intentionally skip malformed scopes/packages and continue, especially for module-level parsing; this improves robustness but can hide partial parse loss. Deferred parsing of buffers/packages/method bodies changes what the parse tree contains in early passes.
- Study notes: the loop is explicitly non-recursive and scope-stack driven. It distinguishes “simple argument already decoded” from “complex argument requires pushing parser scope”.

## `sources/bpf-next/drivers/acpi/acpica/psobject.c`
- Purpose: opcode recognition and parse-object creation/completion glue between raw AML bytes and the dispatcher.
- Important symbols: `acpi_ps_get_aml_opcode()`, `acpi_ps_build_named_op()`, `acpi_ps_create_op()`, `acpi_ps_complete_op()`, `acpi_ps_complete_final_op()`.
- Dependencies/integration: uses opcode metadata (`acpi_ps_get_opcode_info()`), parse-arg helpers, namespace/dispatcher callbacks, and parse-tree deletion. Named-op creation delegates name resolution/cataloging to `descending_callback`.
- Risks: unknown opcode handling differs by pass and by disassembler build; normal builds may skip bad opcodes and continue. Error cleanup for namespace-affecting ops explicitly removes `Region`/`DataRegion` nodes, showing that parse failures can leave partially created namespace state.
- Study notes: this file is where parser control exceptions (`AE_CTRL_*`) are translated into stack manipulations and parse-tree cleanup. The named-op path is especially important because it interleaves parsing with namespace creation/lookup.

## `sources/bpf-next/drivers/acpi/acpica/psopcode.c`
- Purpose: static master AML opcode metadata table.
- Important symbols: `acpi_gbl_aml_op_info[AML_NUM_OPCODES]`, populated via `ACPI_OP(...)`. Each entry carries parser args, interpreter args, object type, class, execution type, and flags such as `AML_HAS_ARGS`, `AML_NAMED`, `AML_DEFER`, `AML_NSOBJECT`, `AML_CREATE`.
- Dependencies/integration: consumed by parser and interpreter dispatch code to decide allocation shape, parse strategy, namespace behavior, and operand semantics.
- Risks: this table is a schema-like single source of truth; any mismatch between opcode metadata and actual parser/interpreter expectations will cascade widely. Internal pseudo-opcodes (`AML_INT_*`) share the same table, so parser-only semantics live beside real AML opcodes.
- Study notes: the large comment block is valuable because it summarizes which opcodes create namespace nodes, open scopes, or defer executable bodies.

## `sources/bpf-next/drivers/acpi/acpica/psopinfo.c`
- Purpose: lookup helpers over opcode metadata, plus compact opcode-to-table index maps.
- Important symbols: `acpi_ps_get_opcode_info()`, `acpi_ps_get_opcode_name()`, `acpi_ps_get_argument_count()`, `acpi_gbl_short_op_index[256]`, `acpi_gbl_long_op_index[NUM_EXTENDED_OPCODE]`, `acpi_gbl_argument_count[]`.
- Dependencies/integration: parser and interpreter hot paths use this file for constant-time opcode classification. Extended opcodes are handled by `AML_EXTENDED_OPCODE` prefix plus a second-byte index.
- Risks: invalid opcodes always map to `_UNK` metadata instead of returning null, so callers must treat “unknown” as a real class. The short/long index tables are dense, hand-maintained mappings and are easy places for specification drift bugs.
- Study notes: this file explains how ACPICA keeps parsing table-driven despite AML’s mixed 8-bit and prefixed 16-bit opcodes.

## `sources/bpf-next/drivers/acpi/acpica/psparse.c`
- Purpose: top-level parser execution control, including opcode sizing, parse-state transitions, subtree deletion/replacement policy, and nested-method walk management.
- Important symbols: `acpi_ps_get_opcode_size()`, `acpi_ps_peek_opcode()`, `acpi_ps_complete_this_op()`, `acpi_ps_next_parse_state()`, `acpi_ps_parse_aml()`.
- Dependencies/integration: coordinates parser loop (`acpi_ps_parse_loop()`), interpreter method execution state (`acpi_ds_*`, `acpi_ex_*`), thread/walk-state stacks, and implicit return handling. It is the outer control loop for both method execution and table execution.
- Risks: `acpi_ps_complete_this_op()` conditionally replaces completed subtrees with placeholder return-value ops to preserve parent semantics while deleting children; this is subtle and tightly coupled to opcode classes. `acpi_ps_parse_aml()` intentionally continues across nested method calls without recursion, so walk-state stack correctness is critical.
- Study notes: this file is the best place to understand ACPICA’s non-recursive execution model: parse loop returns `AE_CTRL_TRANSFER`, then `acpi_ps_parse_aml()` pushes a new walk state and later restarts the caller.

## `sources/bpf-next/drivers/acpi/acpica/psscope.c`
- Purpose: parser scope-stack management.
- Important symbols: `acpi_ps_get_parent_scope()`, `acpi_ps_has_completed_scope()`, `acpi_ps_init_scope()`, `acpi_ps_push_scope()`, `acpi_ps_pop_scope()`, `acpi_ps_cleanup_scope()`.
- Dependencies/integration: uses generic state objects as scope frames, storing current op, remaining arg list, arg count, `pkg_end`, and `arg_end`. The main parse loop and completion logic rely on these frames.
- Risks: fixed-arg scopes use `ACPI_MAX_PTR` as `arg_end`, while varargs scopes use `pkg_end`; logic bugs here would mis-terminate scopes. Cleanup is manual and required on all exits.
- Study notes: the parser is effectively a stack machine over `union acpi_generic_state`; understanding these frames makes `psloop.c` much easier to follow.

## `sources/bpf-next/drivers/acpi/acpica/pstree.c`
- Purpose: parse-tree utilities for argument access, argument append, and depth-first traversal.
- Important symbols: `acpi_ps_get_arg()`, `acpi_ps_append_arg()`, `acpi_ps_get_depth_next()`. Optional obsolete helper `acpi_ps_get_child()` is compile-guarded out unless enabled.
- Dependencies/integration: depends on opcode metadata to decide whether an opcode legally has argument subobjects. Parse creation and deletion paths use `append_arg`, while tree walkers/disassemblers use `get_depth_next`.
- Risks: `acpi_ps_append_arg()` increments `arg_list_length` while walking the appended chain, so reusing an already-linked list would distort counts and parents. `get_depth_next()` stops when it encounters `origin` in parent argument chains, so callers must supply a correct subtree root.
- Study notes: ACPICA models child lists as singly linked `value.arg` + `next` chains, not arrays; most parser tree operations in adjacent files depend on that representation.

## `sources/bpf-next/drivers/acpi/acpica/psutils.c`
- Purpose: parser-local utility routines for parse-op allocation, initialization, freeing, and a few low-level character/name helpers.
- Important symbols: `acpi_ps_create_scope_op()`, `acpi_ps_init_op()`, `acpi_ps_alloc_op()`, `acpi_ps_free_op()`, `acpi_ps_is_leading_char()`, `acpi_ps_get_name()`, `acpi_ps_set_name()`.
- Dependencies/integration: allocation shape is driven by opcode flags from `acpi_ps_get_opcode_info()`, selecting generic vs extended parse-object caches (`acpi_gbl_ps_node_cache`, `acpi_gbl_ps_node_ext_cache`). Scope creation seeds the root parse op with `ACPI_ROOT_NAME`.
- Risks: parse-object layout depends on `common.flags` such as `ACPI_PARSEOP_GENERIC`; name accessors silently no-op for generic ops. Cache misuse would corrupt parser state broadly because these objects are reused heavily.
- Study notes: this file shows the parser’s memory-optimization strategy: generic parse ops are the fast path, while named/deferred/bytelist ops use larger cached objects.

## `sources/bpf-next/drivers/acpi/acpica/pswalk.c`
- Purpose: parse-tree destruction walker.
- Important symbols: `acpi_ps_delete_parse_tree()`.
- Dependencies/integration: walks children via `acpi_ps_get_arg()` and frees nodes via `acpi_ps_free_op()`. Debug builds can print opcode names and selected literal/namepath values during deletion.
- Risks: deletion is iterative and uses `parent` tracking to distinguish descent from ascent; correctness depends on well-formed parent/next links. If tree structure is already corrupted, this walker could mis-traverse.
- Study notes: this is the parse-tree analogue of namespace walkers: explicit iterative depth-first traversal, chosen to avoid recursion.

## `sources/bpf-next/drivers/acpi/acpica/psxface.c`
- Purpose: parser/execution external interfaces for debug tracing, method execution, and table execution.
- Important symbols: `acpi_debug_trace()`, `acpi_ps_execute_method()`, `acpi_ps_execute_table()`, helper `acpi_ps_update_parameter_list()`.
- Dependencies/integration: bridges evaluation info into walk-state creation (`acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`), method concurrency (`acpi_ds_begin_method_execution`), parser execution (`acpi_ps_parse_aml`), implicit-return policy, and interpreter locking for table execution.
- Risks: method execution temporarily bumps references on all input parameters, then decrements afterward; leaks or premature frees would show here first. Internal-only methods bypass AML parsing and depend on a direct implementation callback returning state consistently. Table execution may push an initial scope node when loading below root.
- Study notes: this is the topmost parser-facing execution entry. `acpi_ps_execute_method()` makes the runtime model clear: create root parse op, initialize walk state, optionally seed implicit return `0`, then parse/execute AML in one pass.
