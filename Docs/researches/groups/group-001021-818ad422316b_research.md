## `sources/bpf-next/drivers/acpi/acpica/dbmethod.c`
- Purpose: AML debugger support for live method execution control: setting breakpoints, forcing single-step-to-call, mutating method args/locals or integer namespace nodes, optional disassembly, and batch evaluation of methods/objects.
- Important symbols: `acpi_db_set_method_breakpoint`, `acpi_db_set_method_call_breakpoint`, `acpi_db_set_method_data`, `acpi_db_evaluate_object`, `acpi_db_walk_for_execute`, `acpi_db_walk_for_execute_all`; `ACPI_DISASSEMBLER` gates disassembly helpers; globals like `acpi_gbl_step_to_next_call` and `acpi_gbl_method_executing` coordinate with the interpreter/debugger.
- Dependencies/integration: leans on namespace lookup, parse/walk state, method locals/args storage (`acpi_ds_store_object_to_local`), ACPICA predefined-name metadata, and `acpi_walk_namespace` for batch execution. `acpi_db_evaluate_object` is the common execution backend for `Evaluate/Execute/All`.
- Risks/study notes: several paths intentionally ignore evaluation failures after printing; `acpi_db_evaluate_object` and predefined walkers do not free `return_obj.pointer` after `ACPI_ALLOCATE_BUFFER`; `acpi_db_disassemble_method` has multiple early-return error paths after allocations/owner-id setup, so it is worth tracing cleanup behavior carefully.

## `sources/bpf-next/drivers/acpi/acpica/dbnames.c`
- Purpose: namespace-oriented debugger commands: scope changes, namespace dumps, wildcard name search, predefined-name validation, object listings/counts, field reads, integrity checks, reference scans, and `_PRT`-based bus inspection.
- Important symbols: `acpi_db_object_types` maps CLI object keywords to ACPI types; `acpi_db_set_scope`, `acpi_db_dump_namespace*`, `acpi_db_find_name_in_namespace`, `acpi_db_display_objects`, `acpi_db_display_fields`, `acpi_db_check_integrity`, `acpi_db_get_bus_info`.
- Dependencies/integration: mostly built around `acpi_walk_namespace`, pathname helpers, `acpi_get_object_info`, object dumping helpers, and predefined-name metadata/compliance checks. It is a read-heavy debugger surface over ACPICA namespace state.
- Risks/study notes: scope handling mutates global debugger scope buffers and accepts relative paths; wildcard matching is fixed to 4-char namesegs with `?`; field display assumes region-field attachment layout is valid; `display_count_arg` is unused in `acpi_db_display_objects`, suggesting a stale interface.

## `sources/bpf-next/drivers/acpi/acpica/dbobject.c`
- Purpose: short-form decoding and display of internal ACPICA objects, namespace nodes, method locals, and arguments, especially for debugger/error output.
- Important symbols: `acpi_db_dump_method_info`, `acpi_db_decode_internal_object`, `acpi_db_display_internal_object`, `acpi_db_decode_locals`, `acpi_db_decode_arguments`; `acpi_db_decode_node` is the namespace-node formatter.
- Dependencies/integration: consumes `acpi_walk_state`, pseudo-nodes for args/locals, operand descriptor typing, and reference-class metadata from the interpreter. `acpi_db_dump_method_info` is the debugger-side companion to runtime error reporting.
- Risks/study notes: display coverage is selective, especially for reference classes and object subtypes; some outputs depend on a live `walk_state` to dereference locals/args; device/thermal nodes are treated specially because they may lack attached objects.

## `sources/bpf-next/drivers/acpi/acpica/dbstats.c`
- Purpose: debugger `STATS` subcommands for allocation, namespace object, cache/memory, mutex/misc, object-size, table, and stack statistics.
- Important symbols: `acpi_db_stat_types`, `acpi_db_display_statistics`, `acpi_db_count_namespace_objects`, `acpi_db_enumerate_object`, `acpi_db_classify_one_object`; compile-time behavior changes under `ACPI_DBG_TRACK_ALLOCATIONS`, `ACPI_USE_LOCAL_CACHE`, and `ACPI_DEBUG_OUTPUT`.
- Dependencies/integration: pulls from ACPICA global counters/lists and walks the namespace with `acpi_ns_walk_namespace`; recursive enumeration includes subobjects such as packages, device notify handlers, region handlers, and processor/thermal substructures.
- Risks/study notes: object counting is intentionally recursive and debugger-only, so double-count sensitivity and deep package recursion are accepted tradeoffs; the zeroing loop stops at `ACPI_TYPE_NS_NODE_MAX - 1`, which deserves scrutiny; `TABLES` is explicitly unimplemented.

## `sources/bpf-next/drivers/acpi/acpica/dbtest.c`
- Purpose: active debugger test harness that exercises namespace data objects through interpreter-driven reads/writes and can batch-evaluate predefined names.
- Important symbols: `acpi_db_execute_test`, `acpi_db_test_all_objects`, per-type testers (`acpi_db_test_integer_type`, `..._buffer_type`, `..._string_type`, `..._package_type`, `..._field_unit_type`), and embedded AML bytecode for synthetic methods `\\_T98`/`\\_T99`.
- Dependencies/integration: installs temporary control methods with `acpi_install_method`, uses `acpi_evaluate_object` to force the AML interpreter to perform reads/writes, and walks the entire namespace for supported object types.
- Risks/study notes: this code mutates live ACPI objects and can touch system memory/I/O/PCI config fields; default arguments for predefined methods are synthetic and sometimes intentionally “garbage”; predefined-name evaluation also appears to leave allocated return buffers unfreed.

## `sources/bpf-next/drivers/acpi/acpica/dbutils.c`
- Purpose: shared debugger utility code for command matching, output routing, external-object dumping, namestring normalization, namespace lookup, and small formatting helpers.
- Important symbols: `acpi_db_match_argument`, `acpi_db_set_output_destination`, `acpi_db_dump_external_object`, `acpi_db_prep_namestring`, `acpi_db_local_ns_lookup`, `acpi_db_uint32_to_hex_string`; obsolete helpers are gated by `ACPI_OBSOLETE_FUNCTIONS`.
- Dependencies/integration: ties debugger command parsing to ACPICA globals for console/file debug level selection, and bridges user-facing path syntax to namespace internals via `acpi_ns_internalize_name` and `acpi_ns_lookup`.
- Risks/study notes: `acpi_db_match_argument` accepts prefix matches by checking `strstr(...) == name`, so ambiguous abbreviations resolve to first match; path prep uppercases and rewrites separators in place; local namespace lookup always starts from root, not current debugger scope.

## `sources/bpf-next/drivers/acpi/acpica/dbxface.c`
- Purpose: external AML debugger interface: command-loop entry, breakpoint signaling, single-step control, and debugger lifecycle initialization/termination.
- Important symbols: `acpi_db_start_command`, `acpi_db_signal_break_point`, `acpi_db_single_step`, `acpi_initialize_debugger`, `acpi_terminate_debugger`, `acpi_set_debugger_thread_id`; `ACPI_DISASSEMBLER` enables richer step display.
- Dependencies/integration: sits directly on interpreter execution flow, using `acpi_ex_exit_interpreter`/`acpi_ex_enter_interpreter` around the command loop, global debugger state, OS debugger hooks, and parse objects for opcode display.
- Risks/study notes: single-step logic multiplexes user breakpoints, internal step-over breakpoints, and thread gating; it temporarily nulls `op->common.next` for isolated disassembly output; multithreaded debugger mode depends on OSL synchronization and background command-execution thread setup.

## `sources/bpf-next/drivers/acpi/acpica/dsargs.c`
- Purpose: deferred execution of AML arguments for static objects whose true values are computed later, including regions, fields, buffers, packages, and buffer/bank fields.
- Important symbols: internal two-pass helper `acpi_ds_execute_arguments`; exported entry points `acpi_ds_get_buffer_field_arguments`, `acpi_ds_get_bank_field_arguments`, `acpi_ds_get_buffer_arguments`, `acpi_ds_get_package_arguments`, `acpi_ds_get_region_arguments`.
- Dependencies/integration: builds synthetic `AML_INT_EVAL_SUBTREE_OP` parse roots, performs a load-pass parse and then execute pass, and updates address-range tracking for bank fields/regions after successful evaluation.
- Risks/study notes: late evaluation is guarded by `AOPOBJ_DATA_VALID`; region and bank-field setup depend on a secondary “extra” descriptor carrying deferred AML metadata; this file is central to understanding why many namespace objects are only partially initialized at load time.

## `sources/bpf-next/drivers/acpi/acpica/dscontrol.c`
- Purpose: execution-time handling of AML control opcodes `If`, `Else`, `While`, `Return`, `Breakpoint`, `Break`, `Continue`, and `Noop`.
- Important symbols: `acpi_ds_exec_begin_control_op` and `acpi_ds_exec_end_control_op`; control-state stack objects carry predicate position, loop package end, opcode, and timeout data.
- Dependencies/integration: tightly coupled to walk-state control stacks, result stacks, operand creation/resolution, and debugger/OS breakpoint signaling. `AE_CTRL_*` statuses drive interpreter control flow.
- Risks/study notes: `While` uses timer-based infinite-loop escape logic derived from `acpi_gbl_max_loop_iterations`; `Return` has subtle reference-resolution rules, especially preserving `Index` references; `Break`/`Continue` unwind nested non-while control states until a `While` frame is found.

## `sources/bpf-next/drivers/acpi/acpica/dsdebug.c`
- Purpose: dispatcher-side debug-only method stack dumping and pathname printing for method execution failures.
- Important symbols: `acpi_ds_print_node_pathname` and `acpi_ds_dump_method_stack`; the entire implementation is compiled only under `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER`, with a no-op stub otherwise.
- Dependencies/integration: used from method error handling, walks thread-linked walk states, prints current and caller methods, and optionally disassembles the currently failing ASL op when the disassembler is present.
- Risks/study notes: current-op display temporarily severs `op->common.next`; when disabled at build time, all this diagnostic context disappears, so behavior must be reasoned about through callers rather than runtime logs.

## `sources/bpf-next/drivers/acpi/acpica/dsfield.c`
- Purpose: dispatcher support for creating buffer fields, operation-region fields, bank fields, and index fields, including namespace entry creation and field-list parsing.
- Important symbols: `acpi_ds_create_buffer_field`, `acpi_ds_get_field_names`, `acpi_ds_create_field`, `acpi_ds_init_field_objects`, `acpi_ds_create_bank_field`, `acpi_ds_create_index_field`; `ACPI_ASL_COMPILER` adds `acpi_ds_create_external_region`.
- Dependencies/integration: mixes namespace lookups, parse-op traversal, `acpi_create_field_info`, deferred AML storage in secondary objects, and `acpi_ex_prep_field_value` to finish field-object construction.
- Risks/study notes: field bit-position overflow is explicitly checked; `Connection()` handling switches between inline resource buffers and named templates; bank-field creation overloads `info.data_register_node` to stash the parent parse op, which is documented as a workaround/hack.

## `sources/bpf-next/drivers/acpi/acpica/dsinit.c`
- Purpose: post-table-load namespace walk that initializes objects owned by a table, primarily operation regions and control methods, while collecting summary counts.
- Important symbols: `acpi_ds_init_one_object` and `acpi_ds_initialize_objects`; counts include objects, devices, regions, methods, serialized methods, and auto-converted methods.
- Dependencies/integration: filters by table `owner_id`, calls `acpi_ds_initialize_region`, optionally `acpi_ds_auto_serialize_method`, and uses `acpi_ns_walk_namespace` without the usual reader lock as an intentional load-time choice.
- Risks/study notes: per-object failures are logged but do not abort the walk; method auto-serialization only applies to non-serialized methods and depends on global policy `acpi_gbl_auto_serialize_methods`; summary logging distinguishes DSDT from other AML tables.

## `sources/bpf-next/drivers/acpi/acpica/dsmethod.c`
- Purpose: core control-method lifecycle management: auto-serialization scanning, exception processing, mutex creation, method entry, nested call setup, restart after callee return, and termination/cleanup.
- Important symbols: `acpi_ds_auto_serialize_method`, `acpi_ds_detect_named_opcodes`, `acpi_ds_method_error`, `acpi_ds_begin_method_execution`, `acpi_ds_call_control_method`, `acpi_ds_restart_control_method`, `acpi_ds_terminate_control_method`.
- Dependencies/integration: central bridge among parser, interpreter, namespace deletion, owner-id management, sync-level/mutex rules, implicit-return handling, and trace hooks. It is the main state machine around ACPICA method execution.
- Risks/study notes: concurrency handling is subtle: lazy mutex allocation, recursive acquisition depth, sync-level validation, and delayed permanent serialization via `ACPI_METHOD_SERIALIZED_PENDING`; termination deletes method-created namespace objects unless execution is module-level or still concurrent.

## `sources/bpf-next/drivers/acpi/acpica/dsmthdat.c`
- Purpose: storage model for control-method locals and arguments, including pseudo-namespace nodes, initialization, get/set/delete helpers, and `Store()` semantics for args/locals.
- Important symbols: `acpi_ds_method_data_init`, `acpi_ds_method_data_delete_all`, `acpi_ds_method_data_init_args`, `acpi_ds_method_data_get_node`, `acpi_ds_method_data_get_value`, `acpi_ds_store_object_to_local`; internal helpers manage reference counts and slot deletion.
- Dependencies/integration: used by operand resolution and method execution; pseudo-nodes with `ANOBJ_METHOD_ARG`/`ANOBJ_METHOD_LOCAL` let `RefOf`/`DeRefOf` treat locals and args like namespace objects.
- Risks/study notes: uninitialized args/locals raise AML errors unless interpreter slack is enabled, in which case zero-integer objects are synthesized; storing into an arg that contains a `RefOf` reference performs indirect store to the target node, a key ACPICA semantic edge case.

## `sources/bpf-next/drivers/acpi/acpica/dsobject.c`
- Purpose: conversion between parse objects and compact internal operand objects, plus namespace-node attachment for named objects.
- Important symbols: `acpi_ds_build_internal_object`, `acpi_ds_build_internal_buffer_obj`, `acpi_ds_create_node`, `acpi_ds_init_object_from_op`.
- Dependencies/integration: relies on opcode metadata (`acpi_ps_get_opcode_info`), namespace lookup, method-data pseudo-nodes, and object constructors. Package/namepath handling preserves unresolved references for later fixup rather than forcing immediate resolution.
- Risks/study notes: package elements intentionally allow unresolved namepaths by storing scope and AML pointers; string objects point into ACPI table memory and are flagged `AOPOBJ_STATIC_POINTER`; buffer/package initialization depends on caller-populated walk-state operands for namespace-node backpointers.

## `sources/bpf-next/drivers/acpi/acpica/dsopcode.c`
- Purpose: dispatcher runtime support for evaluating operands of region, table-region, data-object, bank-field, and buffer-field declarations and finalizing the resulting objects.
- Important symbols: `acpi_ds_initialize_region`, `acpi_ds_eval_buffer_field_operands`, `acpi_ds_eval_region_operands`, `acpi_ds_eval_table_region_operands`, `acpi_ds_eval_data_object_operands`, `acpi_ds_eval_bank_field_operands`; internal helper `acpi_ds_init_buffer_field` does the field bit math.
- Dependencies/integration: uses operand creation/resolution, namespace-attached objects, address-range bookkeeping, table lookup APIs, and field/object prep helpers. This is the execution-side complement to the creation logic in `dsfield.c`/`dsobject.c`.
- Risks/study notes: `CreateField` length-zero is rejected, and all create-field variants enforce target-buffer bounds; zero-length opregions only warn; buffer-field lifetime management manually adjusts the host buffer reference count to match the field object, which is an important ownership detail to verify when tracing leaks or premature frees.
