## `sources/bpf-next/drivers/acpi/acpica/evsci.c`
- Purpose: low-level SCI/GPE interrupt entrypoints for ACPICA when `!ACPI_REDUCED_HARDWARE`; bridges the OS-installed SCI interrupt into fixed-event, GPE, and host SCI handler dispatch.
- Important symbols: `acpi_ev_sci_dispatch()` walks `acpi_gbl_sci_handler_list` under `acpi_gbl_gpe_lock`; `acpi_ev_sci_xrupt_handler()` is the installed SCI ISR and calls `acpi_ev_fixed_event_detect()`, `acpi_ev_gpe_detect()`, and then host SCI callbacks; `acpi_ev_gpe_xrupt_handler()` is a GPE-only ISR; `acpi_ev_install_sci_handler()`/`acpi_ev_remove_all_sci_handlers()` install/remove the OS interrupt handler using `acpi_gbl_FADT.sci_interrupt`.
- Dependencies: OS services (`acpi_os_install_interrupt_handler`, locks), global event state (`acpi_gbl_gpe_xrupt_list_head`, `acpi_gbl_sci_handler_list`), and fixed/GPE detection helpers from `acevents`.
- Integration role: central interrupt fanout for ACPI events; external registration APIs in `evxface.c` populate the SCI handler list that this file dispatches.
- Risks: callbacks run while holding the GPE spinlock and at interrupt level, so handler latency/reentrancy are critical; `int_status |= ...` accumulates handler bits and assumes all handlers use ACPICA interrupt return conventions.
- Study notes: this file is mostly about ordering and lifetime guarantees from ACPICA init/shutdown; read it together with SCI handler registration in `evxface.c`.

## `sources/bpf-next/drivers/acpi/acpica/evxface.c`
- Purpose: exported external ACPI event APIs, mainly notify handlers, SCI handlers, fixed event handlers, GPE handlers, and global lock operations.
- Important symbols/configuration: `acpi_install_notify_handler()`/`acpi_remove_notify_handler()` manage per-object and global notify lists under `ACPI_MTX_NAMESPACE`; `acpi_install_sci_handler()`/`acpi_remove_sci_handler()` manage `acpi_gbl_sci_handler_list` under both `ACPI_MTX_EVENTS` and `acpi_gbl_gpe_lock`; fixed-event APIs install handler state then enable/disable hardware; `acpi_ev_install_gpe_handler()` swaps a GPE from method/notify dispatch to handler/raw-handler dispatch while preserving prior metadata; exported global lock wrappers call interpreter-aware mutex helpers.
- Dependencies: namespace/object services (`acpi_ns_*`, `acpi_ut_*`), event mutexes, GPE internals (`acpi_ev_get_gpe_event_info`, `acpi_ev_add/remove_gpe_reference`, `acpi_ev_detect_gpe`), OS deferred-event drain (`acpi_os_wait_events_complete`).
- Integration role: public surface for drivers/OS code to hook ACPICA event machinery without touching internal lists directly.
- Risks: many paths release a mutex before waiting for deferred work, which is intentional but subtle; GPE handler installation mutates dispatch type and may disable an auto-enabled method-backed GPE; `acpi_remove_fixed_event_handler()` ignores the passed `handler` and always clears the slot after disabling.
- Study notes: good map of ACPICA locking policy: namespace handlers use `ACPI_MTX_NAMESPACE`, event registrations use `ACPI_MTX_EVENTS`, and hot GPE/SCI list mutation additionally takes `acpi_gbl_gpe_lock`.

## `sources/bpf-next/drivers/acpi/acpica/evxfevnt.c`
- Purpose: exported fixed-event and ACPI mode control APIs for non-reduced-hardware systems.
- Important symbols/configuration: `acpi_enable()` transitions from legacy to ACPI mode via `acpi_hw_set_mode()` and polls up to 30,000 times with `acpi_os_stall(100)`; `acpi_disable()` transitions back; `acpi_enable_event()`, `acpi_disable_event()`, and `acpi_clear_event()` manipulate fixed-event enable/status bit registers via `acpi_write_bit_register`; `acpi_get_event_status()` synthesizes `ACPI_EVENT_FLAG_*` bits from handler presence and hardware bits.
- Dependencies: FADT presence (`acpi_gbl_fadt_index`), reduced-hardware flag, low-level hardware helpers (`acpi_hw_get_mode`, `acpi_read/write_bit_register`), fixed-event metadata arrays.
- Integration role: public mode/event control layer used by higher-level handler registration code and OS power/event management.
- Risks: hardware response is verified by rereading enable bits and by mode polling, so failures may be platform-specific and timing-sensitive; `flags` arguments are reserved and unused in enable/disable paths.
- Study notes: fixed events are modeled as simple register bits plus an installed handler slot; compare with GPE APIs in `evxfgpe.c`, which are more stateful and reference-counted.

## `sources/bpf-next/drivers/acpi/acpica/evxfgpe.c`
- Purpose: exported ACPICA APIs for General Purpose Events: initialization, per-GPE enable/disable/state queries, wake configuration, block install/remove, and whole-system GPE toggles.
- Important symbols/configuration: `acpi_update_all_gpes()` finalizes GPE initialization once and may immediately poll pending edge-triggered GPEs; `acpi_enable_gpe()`/`acpi_disable_gpe()` manipulate runtime references, not raw hardware bits; `acpi_set_gpe()` bypasses refcounting for polling-mode style control; wake helpers set `ACPI_GPE_CAN_WAKE`, maintain implicit notify lists, and manipulate `enable_for_wake`; `acpi_install_gpe_block()` creates a user-installed GPE block and attaches it to a device object.
- Dependencies: GPE lookup/walk/create/delete helpers, `acpi_gbl_gpe_lock`, namespace attach/validate helpers, hardware bulk helpers like `acpi_hw_disable_all_gpes()` and `acpi_hw_enable_all_*_gpes()`.
- Integration role: public GPE management API between ACPICA core and host/device drivers, especially for wake configuration and driver-owned GPE blocks.
- Risks: implicit notify setup mutates dispatch type when no handler/method exists; several APIs assume callers understand distinction between runtime enable, wake mask, hardware disable, and raw polling transitions; `acpi_remove_gpe_block()` returns early with `AE_NULL_OBJECT` while still under namespace mutex in the shown code, which is a lock-handling detail worth checking in full context.
- Study notes: reference counting is the main semantic boundary; only `acpi_set_gpe()` intentionally bypasses it. Read together with handler install/remove logic in `evxface.c`.

## `sources/bpf-next/drivers/acpi/acpica/evxfregn.c`
- Purpose: exported address-space/operation-region handler management APIs.
- Important symbols: `acpi_install_address_space_handler_internal()` validates a device handle, installs a space handler via `acpi_ev_install_space_handler()`, and optionally runs `_REG` methods; public wrappers differ only in whether `_REG` runs immediately; `acpi_remove_address_space_handler()` locates the matching handler object, detaches all bound regions with `acpi_ev_detach_region(..., TRUE)`, unlinks the handler, and drops its reference; `acpi_execute_reg_methods()` explicitly runs `_REG` over a subtree/depth.
- Dependencies: namespace mutex/validation, attached-object lookup, region handler/REG execution helpers from `acevents`.
- Integration role: external API for host code that wants to own an ACPI address space such as system memory, I/O, GPIO-like spaces handled elsewhere in ACPICA.
- Risks: `_REG` execution is intentionally coupled to handler install unless the `_no_reg` variant is used; handler removal tears down region associations before freeing the handler object, so ordering matters for correctness.
- Study notes: this file is a thin exported wrapper layer; most policy lives in `acpi_ev_install_space_handler`, `acpi_ev_detach_region`, and `_REG` execution helpers.

## `sources/bpf-next/drivers/acpi/acpica/exconcat.c`
- Purpose: executor support for AML concatenation operators over integers, strings, buffers, and ACPICA’s non-spec extension for arbitrary object types.
- Important symbols: `acpi_ex_do_concatenate()` normalizes operand types, converts operand1 to match operand0’s type, then emits either a buffer (int+int or buf+buf) or string; `acpi_ex_convert_to_object_type_string()` implements the extension by converting unsupported object types to strings like `"[Type Object]"`; `acpi_ex_concat_template()` concatenates two resource templates by stripping each end tag and writing one new `aml_resource_end_tag`.
- Dependencies: conversion helpers from `acinterp`, resource-template helper `acpi_ut_get_resource_end_tag`, integer width globals.
- Integration role: runtime implementation for AML `Concatenate`/resource-template operations used by the interpreter.
- Risks: implicit conversion semantics are driven entirely by operand0 type; integer concatenation is little-endian raw-byte concatenation; string concatenation relies on previously converted null-terminated strings.
- Study notes: this is a good example of ACPICA extending AML behavior for debug/usability while keeping the spec behavior for standard types.

## `sources/bpf-next/drivers/acpi/acpica/exconfig.c`
- Purpose: executor support for dynamic namespace reconfiguration, mainly AML `Load`, `LoadTable`, and `Unload`.
- Important symbols: `acpi_ex_add_table()` creates a `ACPI_REFCLASS_TABLE` handle object carrying a table index; `acpi_ex_load_table_op()` finds a table by signature/OEM IDs, resolves optional root/parameter namespace paths, loads it, initializes new objects, and optionally stores parameter data; `acpi_ex_region_read()` reads a region bytewise through the region handler; `acpi_ex_load_op()` loads a table from a system-memory region or buffer by copying the table first; `acpi_ex_unload_table()` currently warns and returns `AE_NOT_IMPLEMENTED` semantics even though it still validates the handle and calls `acpi_tb_unload_table`.
- Dependencies: table manager (`acpi_tb_*`), namespace lookup/init, interpreter enter/exit around operations that must not hold interpreter lock, address-space dispatch for region-backed loads.
- Integration role: dynamic table ingestion path from AML into ACPICA’s table and namespace subsystems.
- Risks: loaded tables are always copied because backing memory/buffers may become unstable; `Unload` is explicitly unsupported for compatibility/host-support reasons; optional parameter-path store triggers unload cleanup on failure.
- Study notes: watch the interpreter lock transitions around table manager calls; this file is mostly about subsystem boundary management, not AML parsing.

## `sources/bpf-next/drivers/acpi/acpica/exconvrt.c`
- Purpose: core object conversion routines used by the AML executor for implicit/explicit coercions.
- Important symbols: `acpi_ex_convert_to_integer()` accepts integer/buffer/string and uses explicit vs implicit string parsing rules; `acpi_ex_convert_to_buffer()` converts integers to raw little-endian bytes and strings to buffers including a null terminator; `acpi_ex_convert_to_ascii()` is the integer-to-decimal/hex formatter with optional leading-zero suppression; `acpi_ex_convert_to_string()` covers integer and buffer formatting for explicit decimal/hex and implicit hex string conversions; `acpi_ex_convert_to_target_type()` applies AML store-target coercion rules based on runtime arg class and destination type.
- Dependencies: utility parsers/formatters (`acpi_ut_*`), global integer width/bit width, opcode metadata in `walk_state->op_info`.
- Integration role: shared coercion layer for arithmetic, comparison, store, and concatenation paths across the interpreter.
- Risks: conversion semantics are AML-specific, not C-like; buffers convert to integers as raw little-endian data, not parsed text; target-type conversion intentionally downgrades `AE_TYPE` to success so stores can overwrite with a new type when implicit conversion is not allowed.
- Study notes: this file is central to understanding ACPICA’s “first operand determines coercion” behavior seen elsewhere, especially in logical and concatenate operations.

## `sources/bpf-next/drivers/acpi/acpica/excreate.c`
- Purpose: executor helpers that materialize namespace-backed AML objects such as aliases, events, mutexes, regions, processors, power resources, and methods.
- Important symbols: `acpi_ex_create_alias()` collapses alias chains so aliases always point one hop from the real target; `acpi_ex_create_event()` creates an unsignaled OS semaphore-backed event object; `acpi_ex_create_mutex()` creates an OS mutex and stores sync level/node metadata; `acpi_ex_create_region()` creates a region plus secondary-extra object holding AML pointers/scope for deferred region-argument evaluation; `acpi_ex_create_method()` stores AML start/length and decodes method flags into arg count, serialized flag, and sync level.
- Dependencies: namespace attach helpers, OS mutex/semaphore creation, AML flag constants, secondary-object support for regions.
- Integration role: construction layer used while loading/parsing AML namespace objects before later execution/evaluation.
- Risks: regions are created even with invalid space IDs, with failure deferred to runtime use; many objects rely on later runtime initialization or deferred argument evaluation; alias creation intentionally mutates the alias node type based on whether the target is a method.
- Study notes: region creation is especially important because it stores AML locations, not evaluated address/length, which later I/O code depends on.

## `sources/bpf-next/drivers/acpi/acpica/exdebug.c`
- Purpose: runtime support for `Store(..., Debug)` output when debug-object logging is enabled.
- Important symbols/configuration: compiled out under `ACPI_NO_ERROR_MESSAGES`; `acpi_ex_do_debug_object()` prints a structured representation of operand or namespace-node objects, with optional timer prefix controlled by `acpi_gbl_display_debug_timer`; recursively handles packages and several reference classes.
- Dependencies: global debug flags (`acpi_gbl_enable_aml_debug_object`, `acpi_dbg_level`), object/type-name utilities, `acpi_os_printf`, buffer dump helpers.
- Integration role: developer diagnostics path for AML `Debug` object stores.
- Risks: output can recurse through packages/references and may be verbose; buffer dumps are capped at 256 bytes here; invalid descriptors are handled defensively rather than crashing.
- Study notes: useful for understanding ACPICA’s internal object model because it distinguishes named nodes, operand objects, and multiple reference forms.

## `sources/bpf-next/drivers/acpi/acpica/exdump.c`
- Purpose: heavy-duty interpreter/object debug dump support, enabled only under `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER`.
- Important symbols/configuration: large `acpi_exdump_info` tables describe how to print each operand-object flavor; `acpi_ex_dump_object()` is the generic table-driven dumper; `acpi_ex_dump_operand()`/`acpi_ex_dump_operands()` provide execution-time operand dumps; `acpi_ex_dump_namespace_node()` and `acpi_ex_dump_object_descriptor()` dump namespace nodes and attached objects; reference/package-specific helpers provide recursive detail.
- Dependencies: ACPICA debug macros, object layout knowledge (`ACPI_EXD_OFFSET`, `ACPI_EXD_NSOFFSET`), namespace pathname conversion.
- Integration role: internal introspection tool for developers debugging interpreter state and object graphs.
- Risks: table-driven dumping depends on object layout staying consistent; linked-list dumpers explicitly guard against circular lists; region dumping follows `common.next_object` to a secondary object and assumes its type is sane.
- Study notes: this file is effectively a reference for `union acpi_operand_object` structure fields visible to the executor.

## `sources/bpf-next/drivers/acpi/acpica/exfield.c`
- Purpose: high-level field read/write dispatch for AML field units, including special address spaces.
- Important symbols: `acpi_ex_get_protocol_buffer_length()` maps serial-bus protocol IDs to transfer lengths; `acpi_ex_read_data_from_field()` chooses integer vs buffer return shape based on bit length and `CreateField`, special-cases SMBus/GSBus/IPMI/PlatformRt/FFH serial handlers, GPIO, and PCC internal-buffer reads; `acpi_ex_write_data_to_field()` mirrors write handling and invokes PCC handler only when the written offset corresponds to a COMD field.
- Dependencies: buffer/region-field argument evaluators, serial bus helpers, GPIO helpers, global-lock helpers, generic extract/insert helpers in `exfldio.c`.
- Integration role: executor entrypoint for AML field loads/stores before per-datum packing/unpacking logic takes over.
- Risks: PCC handling depends on byte offsets rather than field names by design; field reads may return integers or buffers depending on size/type, which affects callers; special address-space handling bypasses normal region-dispatch paths.
- Study notes: this file sets policy; the bit-level mechanics live in `exfldio.c`.

## `sources/bpf-next/drivers/acpi/acpica/exfldio.c`
- Purpose: low-level field datum I/O, region setup/validation, update-rule handling, and bit packing/unpacking for field accesses.
- Important symbols: `acpi_ex_setup_region()` validates region type/space/length and evaluates region arguments lazily; `acpi_ex_access_region()` computes region-relative byte offsets and invokes the installed address-space handler; `acpi_ex_field_datum_io()` demultiplexes buffer/region/bank/index fields and handles bank/index register programming; `acpi_ex_write_with_update_rule()` implements Preserve / WriteAsOnes / WriteAsZeros; `acpi_ex_extract_from_field()` and `acpi_ex_insert_into_field()` perform multi-datum bit slicing/merging.
- Dependencies: region evaluation, address-space dispatch, buffer-field evaluation, utility bit-mask macros, field metadata from objects created elsewhere.
- Integration role: core field-engine used by higher-level field reads/writes and indirectly by most AML operation-region accesses.
- Risks: code truncates `access_byte_width` to `sizeof(u64)` for the algorithm, so very wide accesses are chunked with care; region-limit validation has a permissive “interpreter slack” path; bit shifts explicitly guard against undefined C shift behavior.
- Study notes: if field semantics look wrong at runtime, this is the file to inspect first; it contains both hardware-region access and AML update-rule semantics.

## `sources/bpf-next/drivers/acpi/acpica/exmisc.c`
- Purpose: assorted executor helpers for object references, math ops, and logical ops.
- Important symbols: `acpi_ex_get_object_reference()` constructs `RefOf`-style local reference objects from namespace nodes or local/arg/debug references; `acpi_ex_do_math_op()` implements arithmetic/bitwise AML opcodes and guards large shift counts with `acpi_gbl_integer_bit_width`; `acpi_ex_do_logical_numeric_op()` handles `LAnd`/`LOr`; `acpi_ex_do_logical_op()` performs type-directed comparisons over integers, strings, and buffers after converting operand1 to operand0’s type.
- Dependencies: conversion helpers from `exconvrt.c`, descriptor-type inspection, object/reference utilities.
- Integration role: compact execution helpers used by AML opcode evaluators elsewhere in the interpreter.
- Risks: logical comparison semantics for strings/buffers are lexicographic over raw bytes plus length tie-breaks; only certain reference classes are accepted by `RefOf`.
- Study notes: this file is a concise summary of AML comparison/coercion rules in executable form.

## `sources/bpf-next/drivers/acpi/acpica/exmutex.c`
- Purpose: AML mutex acquire/release implementation, including recursion depth, sync-level enforcement, per-thread acquired-mutex tracking, and global-lock special handling.
- Important symbols: `acpi_ex_acquire_mutex_object()` is the low-level acquire path with recursive-acquire support and a special branch for `acpi_gbl_global_lock_mutex`; `acpi_ex_acquire_mutex()` enforces AML sync-level ordering and links first-time acquisitions into the thread list; `acpi_ex_release_mutex_object()` decrements depth and releases OS/global lock on final release; `acpi_ex_release_mutex()` verifies ownership and sync-level correctness before restoring previous sync level; `acpi_ex_release_all_mutexes()` force-releases all thread-owned mutexes on interpreter thread exit.
- Dependencies: thread state structures, OS mutex APIs, global-lock event helpers from `acevents`.
- Integration role: concurrency-control core for AML `Acquire`/`Release` and for field/global-lock interactions.
- Risks: sync-level bookkeeping is subtle, especially when multiple mutexes share a level and are released out of order; global lock is intentionally releasable outside strict owner-thread matching; force-release path assumes interpreter-thread teardown semantics.
- Study notes: the `original_sync_level` migration in `acpi_ex_unlink_mutex()` is the key detail preserving correct sync-level restoration.

## `sources/bpf-next/drivers/acpi/acpica/exnames.c`
- Purpose: AML namestring extraction/parsing from raw AML bytecode.
- Important symbols: `acpi_ex_allocate_name_string()` preallocates enough space for root/parent prefixes plus Dual/MultiName prefixes and segments; `acpi_ex_name_segment()` validates and appends a 4-char ACPI name segment, rejecting leading digits and malformed short segments; `acpi_ex_get_name_string()` parses root (`\`), parent (`^`), dual-name, multi-name, null-name, and simple segment forms, with special rules forbidding prefixes for field-unit-associated names.
- Dependencies: AML prefix constants, name validation helpers, ACPICA allocation/logging utilities.
- Integration role: scanner/parser helper used when loading/executing AML that carries encoded namespace paths.
- Risks: malformed prefixed names convert `AE_CTRL_PENDING` into `AE_AML_BAD_NAME`; memory ownership of the returned name string is on the caller.
- Study notes: this file is about AML encoding, not namespace lookup; it turns bytecode names into canonical strings for later resolution.
