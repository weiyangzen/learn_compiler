## `sources/bpf-next/drivers/acpi/acpica/hwsleep.c`
- Purpose: legacy ACPI sleep/wake path using FADT PM1 registers when `!ACPI_REDUCED_HARDWARE`.
- Important symbols: `acpi_hw_legacy_sleep`, `acpi_hw_legacy_wake_prep`, `acpi_hw_legacy_wake`; globals `acpi_gbl_sleep_type_a/b`, `acpi_gbl_sleep_type_a_s0/b_s0`, `acpi_gbl_system_awake_and_running`.
- Dependencies: bit-register metadata via `acpi_hw_get_bit_register_info`; PM register access via `acpi_hw_register_read`, `acpi_hw_write_pm1_control`, `acpi_read_bit_register`, `acpi_write_bit_register`; GPE helpers; AML sleep methods via `acpi_hw_execute_sleep_method`; OS hooks `acpi_os_enter_sleep`, `acpi_os_stall`.
- Integration role: implements the non-reduced-hardware backend selected by higher-level sleep APIs; coordinates PM1 programming, GPE masking, wake-status clearing, and `_WAK/_SST`.
- Risks: hard requirement on interrupt state is only documented, not enforced; global sleep-type state is shared across phases; S4/S5 retry logic depends on long stall and write-only `SLP_EN`; wake wait is open-ended polling on `WAKE_STATUS`.
- Study notes: the code intentionally splits `SLP_TYP` and `SLP_EN` writes for hardware quirks; wake prep forces S0 sleep type on some machines; post-wake re-enables runtime GPEs before invoking `_WAK`.

## `sources/bpf-next/drivers/acpi/acpica/hwtimer.c`
- Purpose: exported ACPICA interface for PM timer resolution, current tick read, and elapsed-time calculation.
- Important symbols: `acpi_get_timer_resolution`, `acpi_get_timer`, `acpi_get_timer_duration`; exports all three with `ACPI_EXPORT_SYMBOL`.
- Important configuration: disabled entirely under `ACPI_REDUCED_HARDWARE`; timer presence comes from `acpi_gbl_FADT.xpm_timer_block.address`; width from `ACPI_FADT_32BIT_TIMER`.
- Dependencies: `acpi_hw_read` for GAS access; `acpi_ut_short_divide`; constants `ACPI_PM_TIMER_FREQUENCY`, `ACPI_USEC_PER_SEC`.
- Integration role: thin public API over FADT timer description, used by code needing stable firmware timer measurements.
- Risks: duration helper only handles one rollover; callers must keep intervals below about 4.6s for 24-bit or ~20 minutes for 32-bit timers; missing timer returns `AE_SUPPORT`.
- Study notes: `acpi_get_timer` truncates to 32 bits even though the underlying read is 64-bit; duration math is done in 64-bit to avoid overflow during multiply.

## `sources/bpf-next/drivers/acpi/acpica/hwvalid.c`
- Purpose: validates AML-triggered I/O port accesses against a protected-port policy, then fronts OS port I/O helpers.
- Important symbols: static `acpi_protected_ports[]`, `acpi_hw_validate_io_request`, `acpi_hw_read_port`, `acpi_hw_write_port`, `acpi_hw_validate_io_block`.
- Important configuration: port legality depends on `acpi_gbl_osi_data` for Windows-compatibility gating and on `acpi_gbl_truncate_io_addresses` for 16-bit truncation.
- Dependencies: OSL port access via `acpi_os_read_port`/`acpi_os_write_port`; status/trace macros; `struct acpi_port_info`.
- Integration role: central safety/compatibility layer for system I/O space accesses initiated through ACPICA.
- Risks: validation supports only 8/16/32-bit widths; partial byte fallback silently skips illegal bytes to mimic other implementations; address truncation can mask caller bugs; table order is assumed.
- Study notes: overlap detection covers all four interval-overlap cases; ports beyond the last protected entry short-circuit to success; block validation just iterates request validation register-by-register.

## `sources/bpf-next/drivers/acpi/acpica/hwxface.c`
- Purpose: public hardware-facing ACPICA APIs for reset, generic GAS read/write, bit-register access, and sleep-type extraction from `\_Sx`.
- Important symbols: `acpi_reset`, `acpi_read`, `acpi_write`, `acpi_read_bit_register`, `acpi_write_bit_register`, `acpi_get_sleep_type_data`.
- Important configuration: reduced-hardware build excludes bit-register helpers; reset only supported for FADT reset register in memory or system I/O, not PCI config.
- Dependencies: low-level `acpi_hw_read/write`, `acpi_hw_register_read/write`, `acpi_hw_get_bit_register_info`, raw hardware lock APIs, namespace evaluation via `acpi_ns_evaluate`.
- Integration role: exported API boundary between ACPICA internals and external consumers needing hardware register or sleep-package access.
- Risks: `acpi_write_bit_register` performs RMW under raw lock and treats PM1 status specially; `acpi_get_sleep_type_data` tolerates non-spec two-integer packages, so firmware quirks are normalized here.
- Study notes: `_Sx` package parsing accepts either one encoded integer or separate A/B integers; `_Sx` absence returns success path through `AE_NOT_FOUND` cleanup without forcing a value.

## `sources/bpf-next/drivers/acpi/acpica/hwxfsleep.c`
- Purpose: exported sleep/wake orchestration layer, plus FACS waking-vector programming and S4 BIOS sleep entry.
- Important symbols: static `acpi_hw_set_firmware_waking_vector`, `acpi_set_firmware_waking_vector`, `acpi_enter_sleep_state_s4bios`, `acpi_enter_sleep_state_prep`, `acpi_enter_sleep_state`, `acpi_leave_sleep_state_prep`, `acpi_leave_sleep_state`.
- Important configuration: legacy-vs-extended backend chosen by `acpi_gbl_reduced_hardware`; `acpi_enter_sleep_state_s4bios` omitted under reduced hardware.
- Dependencies: FACS global `acpi_gbl_FACS`; FADT fields such as `smi_command` and `s4_bios_request`; sleep-type API; AML methods `_PTS`, `_SST`; backend calls into `acpi_hw_legacy_*` or `acpi_hw_extended_*`.
- Integration role: high-level exported suspend/resume path above the concrete hardware backend.
- Risks: waking-vector logic intentionally prefers 32-bit vector semantics due to known resume failures with 64-bit vector use; prep path caches S0 and target sleep types in globals; interrupt-state requirements are contractual.
- Study notes: `_SST` value selection is state-specific; `acpi_enter_sleep_state` validates `SLP_TYP` range before dispatch; S4 BIOS path polls wake status after issuing the SMI command.

## `sources/bpf-next/drivers/acpi/acpica/nsaccess.c`
- Purpose: root namespace bootstrap and the core pathname lookup/create routine.
- Important symbols: `acpi_ns_root_initialize`, `acpi_ns_lookup`; globals touched include `acpi_gbl_root_node`, `acpi_gbl_fadt_gpe_device`, `acpi_gbl_ns_lookup_count`.
- Important configuration: `_OSI` predefined node creation depends on `acpi_gbl_create_osi_method`; ASL compiler and exec-app builds enable special branches.
- Dependencies: namespace mutex, predefined-name table `acpi_gbl_pre_defined_names`, node creation/attachment helpers, search-and-enter engine `acpi_ns_search_and_enter`, scope stack push.
- Integration role: foundational namespace population and resolution service used by table loading, AML execution, and object evaluation.
- Risks: relies on caller holding namespace lock for `acpi_ns_lookup`; path parsing handles AML internal format directly, so segment/prefix bugs would be central; type mismatches usually warn rather than fail.
- Study notes: root init creates static core objects like `_GPE`, `_REV`, `_OS_`, `_GL_`, `_OSI`; lookup carefully distinguishes root prefix, parent prefixes, dual/multi-name prefixes, alias dereference, and optional upward search rules.

## `sources/bpf-next/drivers/acpi/acpica/nsalloc.c`
- Purpose: namespace node allocation, installation, unlinking, and subtree/owner-based deletion.
- Important symbols: `acpi_ns_create_node`, `acpi_ns_delete_node`, `acpi_ns_remove_node`, `acpi_ns_install_node`, `acpi_ns_delete_children`, `acpi_ns_delete_namespace_subtree`, `acpi_ns_delete_namespace_by_owner`.
- Dependencies: object cache `acpi_gbl_namespace_cache`, namespace mutex, object detach/remove-reference helpers, owner IDs from walk state.
- Integration role: lifecycle management for namespace nodes during table load, dynamic method-created nodes, and unload/cleanup paths.
- Risks: deletion helpers assume tree/link invariants hold; `acpi_ns_remove_node` linearly searches sibling list; subtree/owner deletion depends on careful detach-before-delete ordering.
- Study notes: owner IDs let ACPICA tear down all objects originating from one table or method; method-created non-local nodes mark the executing method as namespace-modifying for cleanup tracking.

## `sources/bpf-next/drivers/acpi/acpica/nsarguments.c`
- Purpose: validates method/object argument counts and argument types, especially for predefined ACPI names.
- Important symbols: `acpi_ns_check_argument_types`, `acpi_ns_check_acpi_compliance`, `acpi_ns_check_argument_count`.
- Dependencies: predefined metadata in `acpredef.h`, node method metadata, warning macros, `ANOBJ_EVALUATED` suppression flag.
- Integration role: front-end validation layer invoked before method/object evaluation in `nseval.c`.
- Risks: repeated warnings are suppressed by marking nodes evaluated, which also suppresses later diagnostics; non-predefined names only get count checks, not type checks.
- Study notes: predefined checks compare caller-supplied args against ACPI spec, while non-predefined checks compare against AML-declared param count; non-method objects with args only generate informational diagnostics.

## `sources/bpf-next/drivers/acpi/acpica/nsconvert.c`
- Purpose: conversion helpers used to repair or normalize returned predefined-method objects.
- Important symbols: `acpi_ns_convert_to_integer`, `acpi_ns_convert_to_string`, `acpi_ns_convert_to_buffer`, `acpi_ns_convert_to_unicode`, `acpi_ns_convert_to_resource`, `acpi_ns_convert_to_reference`.
- Dependencies: object constructors in `acpi_ut_*`, interpreter conversion helpers `acpi_ex_convert_to_*`, namespace name internalization/lookup, resource end-tag constants.
- Integration role: conversion backend for return-value repair logic in `nsrepair.c`.
- Risks: conversions are intentionally permissive for firmware bugs; integer-from-buffer caps at 8 bytes; reference conversion assumes source object is a string path and resolves in current scope.
- Study notes: resource conversion fabricates a minimal end-tag buffer for missing/zero/empty returns; Unicode conversion leaves valid buffers unchanged if length is at least 2; package-to-buffer conversion serializes integer elements as DWORDs.

## `sources/bpf-next/drivers/acpi/acpica/nsdump.c`
- Purpose: debug-only namespace dumping utilities for summaries, raw object state, and full paths.
- Important symbols: `acpi_ns_print_pathname`, `acpi_ns_dump_one_object`, `acpi_ns_dump_objects`, `acpi_ns_dump_object_paths`, `acpi_ns_dump_entry`; extra obsolete/ASL-only helpers behind feature macros.
- Important configuration: compiled only with `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER`; some functions further gated by `ACPI_OBSOLETE_FUNCTIONS` or `ACPI_ASL_COMPILER`.
- Dependencies: namespace walk APIs, debug globals `acpi_dbg_level`, path builders, object accessors, dump macros.
- Integration role: developer diagnostics for inspecting namespace topology, ownership, attached objects, and pathnames.
- Risks: mostly observational, but it deliberately locks the namespace for full dumps; raw object dumping follows internal pointers and assumes descriptor integrity.
- Study notes: summary mode prints type-specific fields like method AML pointers, region address/length, field offsets; path-dump mode first computes max depth to align output.

## `sources/bpf-next/drivers/acpi/acpica/nsdumpdv.c`
- Purpose: obsolete debug helper for dumping device objects plus HID/ADR metadata.
- Important symbols: static `acpi_ns_dump_one_device`, `acpi_ns_dump_root_devices`.
- Important configuration: entire file is inert unless both `ACPI_OBSOLETE_FUNCTIONS` and debug output/debugger are enabled.
- Dependencies: `acpi_ns_dump_one_object`, `acpi_get_object_info`, `acpi_get_handle`, `acpi_ns_walk_namespace`.
- Integration role: legacy supplemental debug view layered on top of the general namespace dump code.
- Risks: marked in-file as obsolete; allocates object-info buffers for each device; no production relevance unless old debug configs are used.
- Study notes: traversal starts at `\_SB`; output is gated by `ACPI_LV_TABLES`.

## `sources/bpf-next/drivers/acpi/acpica/nseval.c`
- Purpose: central object/method evaluation routine for namespace nodes.
- Important symbols: `acpi_ns_evaluate`; key info fields include `node`, `prefix_node`, `relative_pathname`, `parameters`, `return_object`, `predefined`, `full_pathname`.
- Dependencies: namespace lookup, predefined matching, argument validators, interpreter entry/exit, method executor `acpi_ps_execute_method`, node-to-value resolver `acpi_ex_resolve_node_to_value`, return-value checker.
- Integration role: main execution gateway used by public evaluation APIs and many internal helpers such as sleep-type extraction and `_INI` invocation.
- Risks: distinguishes methods vs data objects vs non-evaluable types; returns control status `AE_CTRL_RETURN_VALUE` internally then normalizes it; interpreter locking is required even for non-method object resolution due to possible OpRegion access.
- Study notes: method aliases are dereferenced before execution to preserve correct scope; `full_pathname` is allocated for diagnostics and always freed at cleanup; excessive caller arguments are truncated to `ACPI_METHOD_NUM_ARGS`.

## `sources/bpf-next/drivers/acpi/acpica/nsinit.c`
- Purpose: post-load namespace initialization for deferred objects, device `_INI/_STA` processing, and OpRegion `_REG` execution.
- Important symbols: `acpi_ns_initialize_objects`, `acpi_ns_initialize_devices`, `acpi_ns_init_one_package`; static walkers `acpi_ns_init_one_object`, `acpi_ns_find_ini_methods`, `acpi_ns_init_one_device`.
- Dependencies: namespace walks, interpreter lock, package/bank-field argument resolution, `acpi_ev_initialize_op_regions`, `_STA` helper `acpi_ut_execute_STA`, object evaluation.
- Integration role: completes runtime setup after namespace load and before normal device-driver use.
- Risks: object initializer ignores per-object failures to avoid aborting the walk; device init behavior depends on `_STA` semantics and subtree flagging; `_OSI` outcome later toggles `acpi_gbl_truncate_io_addresses`.
- Study notes: it first marks subtrees containing `_INI` to prune later walks; root `_INI` and `\_SB._INI` get explicit early execution; only package and bank-field init remain deferred here.

## `sources/bpf-next/drivers/acpi/acpica/nsload.c`
- Purpose: loads ACPI tables into the namespace and initializes resulting objects.
- Important symbols: `acpi_ns_load_table`; obsolete and future unload helpers are behind feature macros.
- Dependencies: table bookkeeping `acpi_tb_*`, parser entry `acpi_ns_parse_table`, namespace-by-owner cleanup, interpreter-wrapped `acpi_ds_initialize_objects`.
- Integration role: top-level table-load transaction: assign owner ID, parse/load namespace, roll back on failure, then initialize objects/methods.
- Risks: table-load failures trigger owner-based namespace deletion; `AE_ALREADY_EXISTS` and missing `Scope` targets are explicitly called out as bad load cases.
- Study notes: current parse path is single-pass execution-oriented via `acpi_ns_parse_table`; table loaded flag is only set after successful namespace parse.

## `sources/bpf-next/drivers/acpi/acpica/nsnames.c`
- Purpose: builds, formats, and normalizes namespace pathnames.
- Important symbols: `acpi_ns_get_external_pathname`, `acpi_ns_get_pathname_length`, `acpi_ns_handle_to_name`, `acpi_ns_handle_to_pathname`, `acpi_ns_build_normalized_path`, `acpi_ns_get_normalized_pathname`, `acpi_ns_build_prefixed_pathname`, `acpi_ns_normalize_pathname`.
- Dependencies: handle validation, buffer initialization, name externalization, normalized-path builder, root node globals.
- Integration role: shared pathname utility layer for diagnostics, namespace resolution messages, and public handle-to-name/path APIs.
- Risks: `acpi_ns_build_normalized_path` uses AML-style root and separator conventions internally; callers must size buffers correctly; normalization strips trailing underscores aggressively per nameseg.
- Study notes: path builder constructs the name in reverse while walking parents, then reverses the buffer; `no_trailing` removes padding underscores from each segment for prettier external names.

## `sources/bpf-next/drivers/acpi/acpica/nsobject.c`
- Purpose: attach/detach namespace node values and per-node handler-associated data objects.
- Important symbols: `acpi_ns_attach_object`, `acpi_ns_detach_object`, `acpi_ns_get_attached_object`, `acpi_ns_get_secondary_object`, `acpi_ns_attach_data`, `acpi_ns_detach_data`, `acpi_ns_get_attached_data`.
- Dependencies: descriptor typing, reference-count helpers, address-range removal, namespace node/object layouts.
- Integration role: core bridge between namespace nodes and operand objects used throughout evaluation, loading, and cleanup.
- Risks: object chains can mix primary objects, secondary descriptors, and local-data attachments, so list handling is delicate; detaching resets node type to `ACPI_TYPE_ANY`; method AML buffers may be freed if node owns allocated AML.
- Study notes: attaching a namespace node may alias that node’s attached object rather than the node itself; local data attachments are keyed by handler and appended after normal objects.

## `sources/bpf-next/drivers/acpi/acpica/nsparse.c`
- Purpose: namespace-facing AML parse/execute entry points for tables.
- Important symbols: `acpi_ns_execute_table`, `acpi_ns_one_complete_parse`, `acpi_ns_parse_table`.
- Dependencies: table lookup by index, owner-ID lookup, pseudo-method creation, walk-state creation/init, parser `acpi_ps_parse_aml`, table executor `acpi_ps_execute_table`.
- Integration role: translates a raw AML table into either executed module-level code or an explicit parser walk; currently `acpi_ns_parse_table` chooses table execution mode.
- Risks: module-level execution changes parse semantics to single-pass/in-place execution; pseudo-method object lifetime must be managed carefully; OSDT pass1 sets namespace override behavior.
- Study notes: `acpi_ns_execute_table` wraps a whole definition block as a temporary method with `ACPI_METHOD_MODULE_LEVEL`; `acpi_ns_one_complete_parse` remains as the general parser path but is not used by `acpi_ns_parse_table` here.

## `sources/bpf-next/drivers/acpi/acpica/nspredef.c`
- Purpose: validates return values of predefined methods/objects against ACPI spec and dispatches repair logic.
- Important symbols: `acpi_ns_check_return_value`, `acpi_ns_check_object_type`; static helpers `acpi_ns_check_reference`, `acpi_ns_get_bitmapped_type`.
- Dependencies: predefined tables from `acpredef.h`, package checker, simple/complex repair helpers, warning macros.
- Integration role: post-evaluation validation stage in `nseval.c` for firmware-facing predefined names.
- Risks: only predefined names are checked; invalid return objects can be silently repaired and future warnings suppressed by `ANOBJ_EVALUATED`; unsupported return descriptor types map to generic operand-type failures.
- Study notes: bitmapped return types allow multi-type expectations; reference returns are only valid for named references; complex repairs run after type/package validation.

## `sources/bpf-next/drivers/acpi/acpica/nsprepkg.c`
- Purpose: validates returned package objects for predefined names, including nested package forms.
- Important symbols: `acpi_ns_check_package`; static helpers `acpi_ns_check_package_list`, `acpi_ns_check_package_elements`, `acpi_ns_custom_package`.
- Dependencies: predefined package metadata encodings in `acpredef.h`, object-type checker, null-element removal, package wrapping repair.
- Integration role: package-specific branch of predefined return-value validation.
- Risks: behavior depends heavily on encoded package schemas; variable-length package cleanup can mutate returned package contents by removing NULLs; some malformed single-package returns get auto-wrapped.
- Study notes: supports many package classes (`PTYPE1_*`, `PTYPE2_*`, UUID pairs, custom `_BIX`-style package); count mismatches are warned precisely with package/subpackage indexes.

## `sources/bpf-next/drivers/acpi/acpica/nsrepair.c`
- Purpose: repairs common firmware return-value mistakes for predefined names and package elements.
- Important symbols: `acpi_ns_simple_repair`, `acpi_ns_repair_null_element`, `acpi_ns_remove_null_elements`, `acpi_ns_wrap_with_package`; static repair table `acpi_object_repair_info`.
- Dependencies: conversion helpers in `nsconvert.c`, predefined-name matching, object constructors, repair flags such as `ACPI_OBJECT_REPAIRED` and `ACPI_OBJECT_WRAPPED`.
- Integration role: adaptive compatibility layer invoked from predefined return checking before final failure.
- Risks: repair logic deliberately changes returned object identity and type; some repairs are name-specific (`_CRS`, `_DMA`, `_PRS`, `_DEP`, `_MLS`, `_STR`), others are generic based on expected type bitmaps.
- Study notes: missing required package elements can be synthesized as zero integer, empty string, or empty buffer; wrapping is used for BIOSes that return one object where a variable-length package-of-objects was required; removed NULLs only apply to selected variable package classes.
