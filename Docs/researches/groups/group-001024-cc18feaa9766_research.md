## `sources/bpf-next/drivers/acpi/acpica/exoparg1.c`
- Purpose: executes AML opcodes with 0 or 1 input operand across several dispatcher entrypoints (`acpi_ex_opcode_0A_0T_1R`, `1A_0T_0R`, `1A_1T_1R`, `1A_0T_1R`), and writes results into `walk_state->result_obj` or target operands via `acpi_ex_store`.
- Important symbols/config: heavy opcode switch on `walk_state->opcode`; integer-width behavior depends on `ACPI_INTEGER_BIT_SIZE`, `acpi_gbl_integer_nybble_width`, `acpi_gbl_integer_byte_width`; `_OBSOLETE_CODE` gates old `Load` path.
- Dependencies/integration: sits in the AML executor layer and calls core helpers for object creation, conversion, storage, namespace resolution, field reads, mutex/event/system ops, and table load/unload (`acpi_ut_create_*`, `acpi_ex_store`, `acpi_ex_resolve_multiple`, `acpi_ex_get_object_reference`, `acpi_ds_get_*_arguments`, `acpi_ex_system_*`).
- Risks/study notes: this file is reference-count sensitive; `Store`, `RefOf`/`DerefOf`, `ConditionalRefOf`, and conversion ops deliberately reuse or detach operand references. `DerefOf` has many type-dependent paths (named nodes, locals/args, strings, index refs, field refs), so it is a common place for lifetime or operand-type regressions.

## `sources/bpf-next/drivers/acpi/acpica/exoparg2.c`
- Purpose: executes AML opcodes with 2 arguments for no-return (`Notify`), two-target return (`Divide`), one-target return (math/concat/index/conversion), and no-target return (logical ops, `Acquire`, `Wait`).
- Important symbols/config: `walk_state->op_info->flags` drives generic handling for `AML_MATH`, `AML_LOGICAL_NUMERIC`, and `AML_LOGICAL`; `AML_INDEX_OP` builds `ACPI_TYPE_LOCAL_REFERENCE` objects with `ACPI_REFCLASS_INDEX`.
- Dependencies/integration: bridges parser opcode metadata to execution helpers such as `acpi_ex_do_math_op`, `acpi_ut_divide`, `acpi_ex_do_concatenate`, `acpi_ex_concat_template`, `acpi_ev_queue_notify_request`, `acpi_ex_store`, and synchronization helpers.
- Risks/study notes: `Index` carefully distinguishes string/buffer/package indexing and returns bounds-specific AML errors; its reference object feeds later `DerefOf`/store logic in other files. `Divide` returns quotient in `result_obj` and stores remainder separately, so callers must respect ACPICA’s return-object convention rather than the AML argument order.

## `sources/bpf-next/drivers/acpi/acpica/exoparg3.c`
- Purpose: handles 3-argument AML opcodes here limited to `Fatal`, `External`, and `Mid`.
- Important symbols/config: `AML_FATAL_OP` packages arguments into `struct acpi_signal_fatal_info` and conditionally returns `AE_ERROR` unless `ACPI_CONTINUE_ON_FATAL` is defined; `AML_MID_OP` preserves source object kind by allocating the result with `operand[0]->common.type`.
- Dependencies/integration: ties AML fatal signaling to the OS layer with `acpi_os_signal`, and uses `acpi_ex_store` plus manual buffer allocation/copy for substring/subbuffer extraction.
- Risks/study notes: `Mid` shares string/buffer layout fields and then writes through `return_desc->string.*`, so understanding ACPICA’s common object layout matters. `External` is intentionally ignored with logging because it should be dead code in valid AML streams.

## `sources/bpf-next/drivers/acpi/acpica/exoparg6.c`
- Purpose: executes 6-argument AML opcodes, specifically `Match` and `LoadTable`.
- Important symbols/config: static helper `acpi_ex_do_match` implements `MTR/MEQ/MLE/MLT/MGE/MGT` semantics by inverting operand order when calling generic logical helpers so implicit conversion still follows the match object’s type.
- Dependencies/integration: `AML_MATCH_OP` walks package elements and relies on `acpi_ex_do_logical_op`; `AML_LOAD_TABLE_OP` delegates to `acpi_ex_load_table_op`.
- Risks/study notes: `Match` treats `NULL` package elements as non-matching and returns `ACPI_UINT64_MAX` when no match is found, which is easy to mishandle if a caller expects a separate status. The package start index is range-checked before iteration.

## `sources/bpf-next/drivers/acpi/acpica/exprep.c`
- Purpose: prepares field operand objects before runtime use, including access width/byte alignment decoding and type-specific field initialization.
- Important symbols/config: `acpi_ex_decode_field_access` maps AML field flags to bit width and byte alignment, with special handling for `AML_FIELD_ACCESS_ANY` and buffer fields; `acpi_ex_prep_common_field_object` computes `access_byte_width`, `base_byte_offset`, and `start_field_bit_offset`.
- Dependencies/integration: this is the construction path behind region/bank/index/buffer fields and consumes namespace-attached objects, parse-object AML locations, and deferred argument evaluation (`acpi_ns_get_attached_object`, `acpi_ds_get_buffer_arguments`, `acpi_ns_attach_object`).
- Risks/study notes: access semantics differ sharply by field kind; EC fields may widen access for multi-byte reads, bank/index fields take extra references, and bank fields stash AML metadata in `common.next_object->extra`. The `ACPI_UNDER_DEVELOPMENT` access-generation code is currently dormant.

## `sources/bpf-next/drivers/acpi/acpica/exregion.c`
- Purpose: provides default address-space handlers for opregions: system memory, system I/O, PCI config, CMOS, PCI BAR, data table.
- Important symbols/config: `acpi_ex_system_memory_space_handler` caches mappings in `struct acpi_mem_space_context`/`acpi_mem_mapping`; width validation supports 8/16/32/64-bit accesses and optional `ACPI_MISALIGNMENT_NOT_SUPPORTED`.
- Dependencies/integration: executor field access ultimately reaches these handlers through region dispatch; they in turn depend on OS mapping and low-level I/O/PCI hooks (`acpi_os_map_memory`, `acpi_hw_read_port`, `acpi_os_read_pci_configuration`).
- Risks/study notes: system-memory access does manual mapping reuse and page-limited map sizing, so stale mapping management lives outside this file. Several handlers are stubs returning `AE_OK` (`CMOS`, `PCI BAR`), which is notable when reviewing platform coverage.

## `sources/bpf-next/drivers/acpi/acpica/exresnte.c`
- Purpose: resolves a namespace node to a value-bearing internal object or readable field value.
- Important symbols/config: `acpi_ex_resolve_node_to_value` special-cases aliases, devices/thermals/methods, package/buffer deferred argument evaluation, and field-unit reads; it returns objects with incremented references when appropriate.
- Dependencies/integration: used after namespace lookup in generic operand resolution; depends on namespace/type helpers, package/buffer argument evaluation, and field read paths (`acpi_ns_get_attached_object`, `acpi_ds_get_package_arguments`, `acpi_ex_read_data_from_field`).
- Risks/study notes: node type, not attached-object type alone, drives behavior; mismatches log operand-type errors. `ACPI_TYPE_ANY` and unsupported reference classes are hard failures, so malformed namespace state surfaces here early.

## `sources/bpf-next/drivers/acpi/acpica/exresolv.c`
- Purpose: central “resolve to value” layer for stack operands, handling both operand descriptors and namespace nodes, plus a multi-resolution helper for `ObjectType`/`SizeOf`-style queries.
- Important symbols/config: `acpi_ex_resolve_to_value` first resolves operand objects then named nodes; static `acpi_ex_resolve_object_to_value` handles locals/args, index refs, `RefOf`, fields, packages, and buffers; `acpi_ex_resolve_multiple` walks nested references to derive a base type/object.
- Dependencies/integration: this is on the hot path before most opcode execution and coordinates with method data access, namespace attachment, field reads, and package/buffer evaluation.
- Risks/study notes: behavior depends on current opcode in a few places, notably package `Index` dereference suppression for method call and `CopyObject`. `acpi_ex_resolve_multiple` detects circular self-reference only in a narrow case (`obj_desc == operand`), so broader cycles would need external guarantees.

## `sources/bpf-next/drivers/acpi/acpica/exresop.c`
- Purpose: validates and converts opcode operands against runtime argument specifications from opcode metadata.
- Important symbols/config: `acpi_ex_resolve_operands` consumes `op_info->runtime_args` using `GET_CURRENT_ARG_TYPE`/`INCREMENT_ARG_LIST`; `acpi_ex_check_object_type` permits AML constants as reference-like store targets.
- Dependencies/integration: this is the executor’s type gate between parsed AML and opcode handlers, relying on `acpi_ps_get_opcode_info`, `acpi_ex_resolve_to_value`, and implicit conversion helpers for integer/buffer/string coercion.
- Risks/study notes: many AML semantics are encoded here rather than in opcode handlers, especially which operands stay as references. `ARGI_DATAREFOBJ`, target-ref variants, and `Debug` special-casing are worth tracing when store/copy behavior looks surprising.

## `sources/bpf-next/drivers/acpi/acpica/exserial.c`
- Purpose: implements field I/O for GPIO and serial-bus-backed fields (SMBus, IPMI, GSBus, Platform RT, Fixed Hardware).
- Important symbols/config: read/write paths encode bus protocol in the upper 16 bits of `function`; buffer sizing uses fixed constants or `acpi_ex_get_protocol_buffer_length`, and GSBus rejects direct reads for `AML_FIELD_ATTRIB_RAW_PROCESS_BYTES`.
- Dependencies/integration: called from generic field write/read machinery after field objects are prepared; actual transport is delegated to `acpi_ex_access_region` under optional global-lock protection.
- Risks/study notes: write paths require source buffers or integers depending on space; return data is often bidirectional through the same buffer. Header bytes (`Status`, `Length`) are part of the ABI-visible transfer buffer contract.

## `sources/bpf-next/drivers/acpi/acpica/exstore.c`
- Purpose: top-level store dispatcher for AML `Store`-like behavior into namespace nodes, references, package elements, buffers/strings via index refs, locals/args, and `Debug`.
- Important symbols/config: `acpi_ex_store` accepts either named descriptors or reference objects; `acpi_ex_store_object_to_index` treats package writes as object replacement/copy and string/buffer index writes as single-byte stores.
- Dependencies/integration: sits between opcode handlers and lower-level node/object store helpers (`acpi_ex_store_object_to_node`, `acpi_ds_store_object_to_local`, `acpi_ut_copy_iobject_to_iobject`).
- Risks/study notes: package element replacement manually adjusts reference counts based on parent package reference count, which is subtle and easy to break. Byte-wise index writes intentionally collapse all source types to the first byte/LSB.

## `sources/bpf-next/drivers/acpi/acpica/exstoren.c`
- Purpose: resolves source objects for store operations and performs object-to-object stores with optional implicit conversion.
- Important symbols/config: `acpi_ex_resolve_object` constrains source types based on target type and skips extra validation for `CopyObject`; `acpi_ex_store_object_to_object` either copies directly or converts source to the destination type first.
- Dependencies/integration: used by `exstore.c` for named-node stores and relies on `acpi_ex_resolve_to_value`, `acpi_ex_convert_to_target_type`, `acpi_ex_store_string_to_string`, `acpi_ex_store_buffer_to_buffer`.
- Risks/study notes: `source_desc` local is not refreshed after `acpi_ex_resolve_to_value`, so the later type check still consults the pre-resolution pointer; that is worth double-checking as a possible correctness hazard. Package stores replace the destination object rather than mutating in place.

## `sources/bpf-next/drivers/acpi/acpica/exstorob.c`
- Purpose: concrete copy helpers for buffer-to-buffer and string-to-string stores.
- Important symbols/config: buffer stores honor `AOPOBJ_STATIC_POINTER`, zero-fill the destination before copy when it fits, and preserve source buffer flags; string stores may reuse existing mutable storage or allocate a new NUL-terminated buffer.
- Dependencies/integration: these helpers are called only after type compatibility/conversion is established by higher-level store code.
- Risks/study notes: buffer truncation is logged but accepted; string reuse only happens when `length < target_length`, not `<=`, so equal-length copies reallocate if the target is mutable. Static pointers are treated as table-backed memory and never freed in place.

## `sources/bpf-next/drivers/acpi/acpica/exsystem.c`
- Purpose: wraps OS synchronization/sleep services so AML execution can block safely without holding interpreter locks.
- Important symbols/config: wait helpers first attempt non-blocking acquire then call `acpi_ex_exit_interpreter` before blocking and `acpi_ex_enter_interpreter` after wake; `acpi_ex_system_do_stall` enforces ACPICA’s relaxed 255 µs upper bound with warnings above 100 µs.
- Dependencies/integration: used by opcode handlers for `Sleep`, `Stall`, `Wait`, `Signal`, `Reset`, mutex acquisition, and event handling; depends on OS semaphore/mutex APIs.
- Risks/study notes: `ResetEvent` replaces the semaphore object entirely, which assumes no external holder needs old state. Sleep duration is clamped to `ACPI_MAX_SLEEP`, preventing extreme AML delays.

## `sources/bpf-next/drivers/acpi/acpica/extrace.c`
- Purpose: implements interpreter tracing for methods and opcodes under debug builds.
- Important symbols/config: global `acpi_gbl_trace_method_object` tracks active traced method; `acpi_ex_interpreter_trace_enabled` honors `ACPI_TRACE_ENABLED`, optional pathname filtering, and oneshot mode; trace output uses `ACPI_TRACE_POINT`.
- Dependencies/integration: integrates with namespace pathname generation, parser objects, and global debug level/layer state.
- Risks/study notes: tracing mutates global debug masks while a traced method is active, so nested or concurrent tracing expectations should be checked elsewhere. Argument tracing only knows integers and strings; other objects print as `Unknown`.

## `sources/bpf-next/drivers/acpi/acpica/exutils.c`
- Purpose: miscellaneous executor utilities: interpreter lock entry/exit, global lock helpers, integer truncation for 32-bit tables, numeric/string ID formatting, and opregion space-ID validation.
- Important symbols/config: `DEFINE_AML_GLOBALS` causes AML globals to be defined here; `acpi_ex_truncate_for32bit_table` depends on `acpi_gbl_integer_byte_width`; conversion helpers produce EISA ID, decimal integer, and PCI class strings.
- Dependencies/integration: lock helpers wrap `ACPI_MTX_INTERPRETER` and `ACPI_MTX_NAMESPACE`; global-lock helpers call mutex-object helpers tied to `acpi_gbl_global_lock_mutex`.
- Risks/study notes: `acpi_ex_enter_interpreter`/`exit_interpreter` log failures but do not propagate them, so callers assume lock operations are fatal/non-recoverable. `acpi_is_valid_space_id` explicitly whitelists `DATA_TABLE` and `FIXED_HARDWARE` above the predefined range.

## `sources/bpf-next/drivers/acpi/acpica/hwacpi.c`
- Purpose: hardware-mode transition helpers between legacy and ACPI mode for non-reduced-hardware platforms.
- Important symbols/config: compiled out under `ACPI_REDUCED_HARDWARE`; `acpi_hw_set_mode` uses FADT `smi_command`, `acpi_enable`, `acpi_disable`; `acpi_hw_get_mode` reads `ACPI_BITREG_SCI_ENABLE`.
- Dependencies/integration: belongs to the hardware layer and uses FADT globals plus low-level register/port I/O helpers.
- Risks/study notes: unsupported transitions are not always hard errors: if both enable/disable are zero, set-mode returns `AE_OK` after logging. Reduced-hardware systems are treated as permanently ACPI mode.

## `sources/bpf-next/drivers/acpi/acpica/hwesleep.c`
- Purpose: executes extended sleep/wake flows via ACPI 5+ FADT sleep control/status GAS registers.
- Important symbols/config: `acpi_hw_execute_sleep_method` evaluates named control methods with one integer arg; `acpi_hw_extended_sleep` writes `ACPI_X_WAKE_STATUS`, programs `SLP_TYP`/`SLP_EN`, calls `acpi_os_enter_sleep`, and polls wake status.
- Dependencies/integration: driven by higher-level sleep-state entry code and FADT/global sleep-type state (`acpi_gbl_sleep_type_a`, `_SST`, `_WAK` methods).
- Risks/study notes: only `sleep_type_a` is used, per spec note in comments. Wake prep optionally reprograms S0 sleep type if `acpi_gbl_sleep_type_a_s0` is valid, so S0 support affects resume sequencing.

## `sources/bpf-next/drivers/acpi/acpica/hwgpe.c`
- Purpose: low-level General Purpose Event register access, enable/disable/clear/status operations, and bulk runtime/wakeup GPE programming.
- Important symbols/config: gated by `!ACPI_REDUCED_HARDWARE`; core primitives are `acpi_hw_gpe_read`, `acpi_hw_gpe_write`, `acpi_hw_low_set_gpe`, `acpi_hw_clear_gpe`, and enable-mask management via `enable_for_run`, `enable_for_wake`, `mask_for_run`.
- Dependencies/integration: used by the ACPI event subsystem; relies on OS memory/port I/O and GPE list walkers (`acpi_ev_walk_gpe_list`, `acpi_ev_get_gpe_event_info`).
- Risks/study notes: runtime enable respects masks, but wake enable writes `enable_for_wake` directly. `acpi_hw_check_all_gpes` skips one selected GPE under a lock only while resolving its register/mask; the subsequent full walk is unlocked.

## `sources/bpf-next/drivers/acpi/acpica/hwpci.c`
- Purpose: derives a full PCI segment/bus/device/function tuple for a PCI config opregion by walking namespace ancestry from region to root bridge.
- Important symbols/config: temporary singly linked `struct acpi_pci_device` avoids recursion; `_ADR` supplies device/function, while PCI config header and primary/secondary bus-number registers identify bridges.
- Dependencies/integration: combines namespace traversal (`acpi_get_parent`, `acpi_get_type`) with AML numeric evaluation (`METHOD_NAME__ADR`) and OSL PCI config reads.
- Risks/study notes: non-`Device` ancestors and devices lacking `_ADR` are silently ignored. Bus number propagation depends on the prior node being identified as a bridge, so trace `is_bridge` carefully when debugging derived IDs.

## `sources/bpf-next/drivers/acpi/acpica/hwregs.c`
- Purpose: generic ACPI register read/write layer for GAS-described control/status blocks plus PM1/PM2/timer/SMI helper routines.
- Important symbols/config: `acpi_hw_get_access_bit_width` distinguishes FADT-style “register” GAS from region-style GAS; `acpi_hw_validate_register` only accepts SystemMemory/SystemIO and bounds access width against caller max; non-reduced-hardware code adds PM/GPE helpers.
- Dependencies/integration: underpins many hardware paths through `acpi_hw_read`, `acpi_hw_write`, `acpi_hw_register_read`, `acpi_hw_register_write`, and combined PM1 A/B helpers.
- Risks/study notes: reads/writes may span multiple accesses when bit ranges exceed one transfer width; preserved/ignored-bit handling for PM1/PM2 control/status is encoded here, not at call sites. `PCI_Config` GAS access is explicitly unsupported in this layer.
