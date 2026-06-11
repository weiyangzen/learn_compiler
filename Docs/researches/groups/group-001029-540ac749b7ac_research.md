## `sources/bpf-next/drivers/acpi/acpica/utmath.c`
Purpose: ACPICA integer helper layer for 64-bit multiply, shifts, and divide, with software fallbacks for targets lacking native 64-bit math/divide support.

Important symbols/configuration: `ACPI_USE_NATIVE_MATH64` and `ACPI_USE_NATIVE_DIVIDE` switch between macro-driven emulation and direct C operators; core entry points are `acpi_ut_short_multiply`, `acpi_ut_short_shift_left/right`, `acpi_ut_short_divide`, and `acpi_ut_divide`. `uint64_overlay` splits a `u64` into `hi/lo` 32-bit halves for manual arithmetic.

Dependencies/integration: relies on ACPICA math macros such as `ACPI_MUL_64_BY_32`, `ACPI_DIV_64_BY_32`, `ACPI_SHIFT_LEFT_64_BY_32`, `ACPI_SHIFT_RIGHT_64_BY_32`, and ACPICA status/error reporting. These helpers are reused by formatting and string-to-integer conversion code elsewhere in this subset.

Risks: native shift variants do `operand << count` / `>> count` with no local masking, while fallback paths normalize `count & 63`; behavior therefore depends on build configuration for oversized shift counts. `acpi_ut_divide`’s non-native 64/64 path is specialized and subtle, especially its quotient adjustment/remainder reconstruction logic.

Study notes: divide-by-zero is checked consistently and returns `AE_AML_DIVIDE_BY_ZERO`. The file is mainly portability infrastructure for ACPICA on 16/32-bit environments.

## `sources/bpf-next/drivers/acpi/acpica/utmisc.c`
Purpose: grab-bag ACPICA utilities for ID checks, endian conversion, integer width setup, state creation helpers, package walking, and debug pathname printing.

Important symbols/configuration: `acpi_ut_is_pci_root_bridge`, conditional `acpi_ut_is_aml_table`, `acpi_ut_dword_byte_swap`, `acpi_ut_set_integer_width`, `acpi_ut_create_update_state_and_push`, `acpi_ut_walk_package_tree`, and debug-only `acpi_ut_display_init_pathname`. `acpi_ut_set_integer_width` updates globals `acpi_gbl_integer_bit_width`, `acpi_gbl_integer_nybble_width`, and `acpi_gbl_integer_byte_width`.

Dependencies/integration: uses namespace helpers (`acpi_ns_handle_to_pathname`), generic-state stack helpers, and package object layout. `acpi_ut_walk_package_tree` is an internal traversal primitive used by package sizing/conversion logic in `utobject.c`.

Risks: package walker uses manual stack/state management and mixed object/node handling; callback behavior must tolerate null package elements and namespace nodes. Several paths early-return on callback error without locally freeing all transient state, so callers depend on stack discipline and callback correctness.

Study notes: AML-table recognition is compile-target dependent. The package walker distinguishes `ACPI_COPY_TYPE_SIMPLE` vs `ACPI_COPY_TYPE_PACKAGE`, which is the main protocol to understand before following package serialization code.

## `sources/bpf-next/drivers/acpi/acpica/utmutex.c`
Purpose: creates, destroys, acquires, and releases ACPICA’s internal global mutexes/locks.

Important symbols/configuration: initialization/teardown via `acpi_ut_mutex_initialize` and `acpi_ut_mutex_terminate`; per-mutex lifecycle via static `acpi_ut_create_mutex` / `acpi_ut_delete_mutex`; runtime APIs `acpi_ut_acquire_mutex` and `acpi_ut_release_mutex`. `ACPI_MUTEX_DEBUG` enables ordering and re-acquire diagnostics.

Dependencies/integration: wraps OSL primitives like `acpi_os_create_mutex`, `acpi_os_acquire_mutex`, `acpi_os_create_lock`, `acpi_os_create_raw_lock`, and ACPICA globals such as `acpi_gbl_mutex_info`, `acpi_gbl_osi_mutex`, and `acpi_gbl_namespace_rw_lock`. These locks protect owner IDs, memory tracking, `_OSI` list updates, namespace access, and more.

Risks: initialization has several independent allocations but no rollback path on mid-sequence failure. Mutex ordering enforcement exists only under `ACPI_MUTEX_DEBUG`; production builds rely on callers obeying the ordering contract.

Study notes: internal mutex ownership tracking is explicit through `thread_id` and `use_count`, but release path only clears `thread_id` before OSL unlock and does not validate recursion beyond debug checks.

## `sources/bpf-next/drivers/acpi/acpica/utnonansi.c`
Purpose: compatibility layer for non-ANSI or “safe” string helpers used across ACPICA tooling/debug builds.

Important symbols/configuration: always-built `acpi_ut_strlwr`, `acpi_ut_strupr`, `acpi_ut_stricmp`; debug/application-gated safe functions `acpi_ut_safe_strcpy`, `acpi_ut_safe_strcat`, `acpi_ut_safe_strncat`, and `acpi_ut_safe_strncpy`.

Dependencies/integration: uses libc-style `tolower`, `toupper`, `strlen`, `strcpy`, `strcat`, `strncat`, and kernel `strscpy_pad`. `acpi_ut_safe_strncpy` is consumed by debug allocation tracking in `uttrack.c`.

Risks: “safe” helpers only preflight lengths; they assume non-NULL `dest`/`source`. `acpi_ut_safe_strncat` computes `actual_transfer_length` correctly for overflow checks but passes raw `max_transfer_length` to `strncat`, so behavior still depends on the source being at least that long.

Study notes: these helpers are more relevant to ACPICA tools/debug paths than core runtime, which mostly precomputes exact buffer sizes.

## `sources/bpf-next/drivers/acpi/acpica/utobject.c`
Purpose: creates ACPICA internal operand objects, manages descriptor allocation/free, and computes externalized object sizes for API return buffers.

Important symbols/configuration: constructors `acpi_ut_create_internal_object_dbg`, `acpi_ut_create_package_object`, `acpi_ut_create_integer_object`, `acpi_ut_create_buffer_object`, `acpi_ut_create_string_object`; validation/allocation routines `acpi_ut_valid_internal_object`, `acpi_ut_allocate_object_desc_dbg`, `acpi_ut_delete_object_desc`; sizing helpers `acpi_ut_get_simple_object_size`, `acpi_ut_get_package_object_size`, `acpi_ut_get_object_size`.

Dependencies/integration: depends on operand cache `acpi_gbl_operand_cache`, object reference management, package walking via `acpi_ut_walk_package_tree`, pathname sizing via `acpi_ns_get_pathname_length`, and Linux `kmemleak_not_leak`. This is central to ACPICA object lifetime and external object marshaling.

Risks: only a subset of operand/reference types can be converted to external objects; unsupported types return `AE_TYPE`. Region/buffer-field/bank-field objects require a linked secondary `ACPI_TYPE_LOCAL_EXTRA` descriptor, so partial allocation failure handling matters. Size calculations depend on precise alignment rules.

Study notes: the object-size path is a key bridge between interpreter internals and exported `union acpi_object` buffers. Package sizing is recursive but implemented through `ut_walk_package_tree` callbacks rather than recursion.

## `sources/bpf-next/drivers/acpi/acpica/utosi.c`
Purpose: implements ACPICA’s `_OSI` interface database and the internal `_OSI` control-method behavior.

Important symbols/configuration: static `acpi_default_supported_interfaces[]` carries Windows/vendor strings and feature-group strings with flags like `ACPI_OSI_FEATURE`, `ACPI_OSI_OPTIONAL_FEATURE`, `ACPI_OSI_DEFAULT_INVALID`, and version values. APIs include `acpi_ut_initialize_interfaces`, `acpi_ut_interface_terminate`, `acpi_ut_install_interface`, `acpi_ut_remove_interface`, `acpi_ut_update_interfaces`, `acpi_ut_get_interface`, and `acpi_ut_osi_implementation`.

Dependencies/integration: protected by `acpi_gbl_osi_mutex`; interacts with globals `acpi_gbl_supported_interfaces`, `acpi_gbl_osi_data`, and optional `acpi_gbl_interface_handler`. External wrappers live in `utxface.c`.

Risks: the supported-interface list mixes static and dynamic nodes, so teardown/removal logic must preserve ownership rules. `_OSI` behavior materially affects AML execution paths, and `acpi_gbl_osi_data` tracks the newest Windows version requested, which may influence later policy outside this file.

Study notes: optional feature strings start invalid by default and must be enabled dynamically. `_OSI` returns `ACPI_UINT64_MAX` for true, matching ACPICA’s “Ones” semantics.

## `sources/bpf-next/drivers/acpi/acpica/utownerid.c`
Purpose: allocates and frees ACPICA owner IDs used to tag objects created by loaded tables or executing methods.

Important symbols/configuration: `acpi_ut_allocate_owner_id` and `acpi_ut_release_owner_id`. Allocation walks `acpi_gbl_owner_id_mask[]` using `acpi_gbl_last_owner_id_index` and `acpi_gbl_next_owner_id_offset` to spread reuse.

Dependencies/integration: guarded by `ACPI_MTX_CACHES` via `acpi_ut_acquire_mutex` / `acpi_ut_release_mutex`; uses macros like `ACPI_NUM_OWNERID_MASKS`, `ACPI_MUL_32`, `ACPI_DIV_32`, and `ACPI_MOD_32`. These IDs support cleanup of method/table-owned namespace/interpreter artifacts.

Risks: limit is effectively 4095 IDs, with the last bit permanently reserved to avoid overflow. Release clears caller storage before validation, so callers lose the original value even on invalid-release diagnostics.

Study notes: this is a compact bitmap allocator, not a refcounted handle table. Reuse discipline matters because exhaustion is treated as abnormal but possible under deep nesting or leaks.

## `sources/bpf-next/drivers/acpi/acpica/utpredef.c`
Purpose: lookup and formatting support for predefined ACPI method/object metadata.

Important symbols/configuration: `ut_rtype_names[]`; lookup helpers `acpi_ut_get_next_predefined_method`, `acpi_ut_match_predefined_method`, `acpi_ut_get_expected_return_types`. Compiler/help-only additions include `acpi_ut_match_resource_name`, `acpi_ut_display_predefined_method`, `acpi_ut_get_resource_bit_width`, and static `acpi_ut_get_argument_types`.

Dependencies/integration: walks global predefined tables `acpi_gbl_predefined_methods` and `acpi_gbl_resource_names`, and interprets fields like `expected_btypes` and encoded `argument_list`. This supports predefined-name validation and tool-side introspection.

Risks: table walking depends on the package-return convention where a package-info entry immediately follows certain method entries; `acpi_ut_get_next_predefined_method` must stay aligned with table layout. Buffer formatting uses concatenation with caller-provided storage and assumes enough capacity.

Study notes: runtime-facing parts are mostly lookup/formatting helpers; much of the display logic is only compiled for iASL/acpi_help style tools.

## `sources/bpf-next/drivers/acpi/acpica/utprint.c`
Purpose: ACPICA-local `vsnprintf`/`snprintf`/`sprintf` implementation plus number scanning/printing helpers, mainly for environments where libc is not relied upon.

Important symbols/configuration: formatting flags `ACPI_FORMAT_*`; helpers `acpi_ut_bound_string_length`, `acpi_ut_bound_string_output`, `acpi_ut_put_number`, `acpi_ut_scan_number`, `acpi_ut_print_number`, `acpi_ut_format_number`; public formatting entry points `vsnprintf`, `snprintf`, `sprintf`, and application-only stdio wrappers `vprintf`/`printf`/`vfprintf`/`fprintf`.

Dependencies/integration: numeric conversion depends on `acpi_ut_divide` and `acpi_ut_short_multiply` from `utmath.c`; printable digit tables come from ACPICA globals. Application wrappers serialize output with `acpi_gbl_print_lock` and `acpi_gbl_print_buffer`.

Risks: formatting support is intentionally partial; unsupported qualifiers/specifiers fall back to literal output. Signed handling is subtle: some qualifier branches cast through narrower signed types in ways that deserve care when auditing formatting mismatches.

Study notes: return value follows normal `vsnprintf` style of total characters that would have been produced, while output is safely clipped by `end`. This is core infrastructure for ACPICA diagnostics and tools.

## `sources/bpf-next/drivers/acpi/acpica/utresdecode.c`
Purpose: static decode-string tables for ACPI resource descriptor pretty-printing.

Important symbols/configuration: exported arrays like `acpi_gbl_bm_decode`, `acpi_gbl_consume_decode`, `acpi_gbl_mem_decode`, serial-bus/GPIO/UART decode tables, and pin/clock string tables. Entire file is gated behind debug/disassembler/debugger build flags.

Dependencies/integration: included by code that dumps or disassembles resource descriptors; it depends only on shared declarations from `acresrc.h`/`accommon.h`.

Risks: purely table-driven; main maintenance risk is staying aligned with enum/bitfield values used by resource dump code and newer ACPI spec keywords.

Study notes: no algorithms here; it is effectively a string ABI for ACPICA diagnostic output.

## `sources/bpf-next/drivers/acpi/acpica/utresrc.c`
Purpose: validates and walks raw AML resource templates, and provides descriptor length/type helpers.

Important symbols/configuration: global descriptor-size tables `acpi_gbl_resource_aml_sizes[]` and `acpi_gbl_resource_aml_serial_bus_sizes[]`; local type policy table `acpi_gbl_resource_types[]`; core APIs `acpi_ut_walk_aml_resources`, `acpi_ut_validate_resource`, `acpi_ut_get_resource_type`, `acpi_ut_get_resource_length`, `acpi_ut_get_resource_header_length`, `acpi_ut_get_descriptor_length`, `acpi_ut_get_resource_end_tag`.

Dependencies/integration: relies on AML resource layout structs/macros from `acresrc.h`, callback type `acpi_walk_aml_callback`, and ACPICA error reporting. Resource-template consumers can either walk all descriptors or directly locate the end tag.

Risks: validation is table-driven and sensitive to spec updates. `acpi_ut_walk_aml_resources` can synthesize an end-tag callback on malformed buffers, which is helpful for length computation but means callers must distinguish successful completion from `AE_AML_NO_RESOURCE_END_TAG`.

Study notes: serial-bus descriptors get extra validation of `common_serial_bus.type`. This file is the main gatekeeper preventing bogus resource lengths/types from propagating deeper.

## `sources/bpf-next/drivers/acpi/acpica/utstate.c`
Purpose: generic-state stack/object support for interpreter control flow, thread state, package walking, and reference-update bookkeeping.

Important symbols/configuration: stack ops `acpi_ut_push_generic_state` / `acpi_ut_pop_generic_state`; constructors `acpi_ut_create_generic_state`, `acpi_ut_create_thread_state`, `acpi_ut_create_update_state`, `acpi_ut_create_pkg_state`, `acpi_ut_create_control_state`; destructor `acpi_ut_delete_generic_state`.

Dependencies/integration: uses `acpi_gbl_state_cache` through `acpi_os_acquire_object` / `acpi_os_release_object`, sets descriptor subtypes like `ACPI_DESC_TYPE_STATE_THREAD`, and records current thread IDs via `acpi_os_get_thread_id`. Widely used by package walking and interpreter execution.

Risks: cache acquisition returns preallocated memory that is only partially initialized in each constructor, so correctness depends on all relevant per-flavor fields being overwritten before use. Zero thread ID is treated as invalid and coerced to `1`.

Study notes: this is a tagged-union allocator layer, not business logic by itself. Understanding `descriptor_type` values is key to following ACPICA state flows.

## `sources/bpf-next/drivers/acpi/acpica/utstring.c`
Purpose: ACPICA string-display and ACPI-name sanitation helpers.

Important symbols/configuration: `acpi_ut_print_string` emits escaped ASCII for debug output; `acpi_ut_repair_name` replaces invalid ACPI name characters with `_`; tool-only `ut_convert_backslashes` normalizes path separators.

Dependencies/integration: uses `acpi_os_printf`, `acpi_ut_valid_name_char`, namespace constants like `ACPI_ROOT_PATHNAME`, and slack-policy global `acpi_gbl_enable_interpreter_slack`. Name repair feeds namespace robustness when firmware contains invalid names.

Risks: repaired names deliberately mutate the buffer in place, so callers must not pass const storage. Name repair changes observable namespace spellings, which may complicate correlating bad firmware names with logs.

Study notes: the comment says “change invalid characters to `*`” but implementation uses `_`; the code is authoritative. `acpi_ut_print_string` truncates with `...` when `max_length` is hit.

## `sources/bpf-next/drivers/acpi/acpica/utstrsuppt.c`
Purpose: low-level string-to-integer conversion primitives shared by higher-level ACPICA parsing and runtime coercion APIs.

Important symbols/configuration: base-specific converters `acpi_ut_convert_octal_string`, `acpi_ut_convert_decimal_string`, `acpi_ut_convert_hex_string`; prefix/whitespace helpers `acpi_ut_remove_leading_zeros`, `acpi_ut_remove_whitespace`, `acpi_ut_detect_hex_prefix`, `acpi_ut_remove_hex_prefix`, `acpi_ut_detect_octal_prefix`; internal overflow helpers `acpi_ut_insert_digit`, `acpi_ut_strtoul_multiply64`, `acpi_ut_strtoul_add64`.

Dependencies/integration: uses `acpi_ut_short_divide` for overflow prechecks, `acpi_ut_ascii_char_to_hex`, and global integer-width policy `acpi_gbl_integer_bit_width`. Higher-level frontends in `utstrtoul64.c` build on these routines.

Risks: runtime and compiler builds intentionally diverge on invalid-digit handling; non-digit terminates quietly at runtime but produces specific parse errors under `ACPI_ASL_COMPILER`. Overflow rules also vary depending on current global integer width.

Study notes: multiplication/addition helpers explicitly enforce both 64-bit and optional 32-bit limits, which is the main correctness hook for ACPICA numeric parsing.

## `sources/bpf-next/drivers/acpi/acpica/utstrtoul64.c`
Purpose: top-level ACPICA string-to-unsigned-integer APIs for full 64-bit parsing, plus spec-specific implicit/explicit runtime conversions.

Important symbols/configuration: `acpi_ut_strtoul64`, `acpi_ut_implicit_strtoul64`, and `acpi_ut_explicit_strtoul64`. Base detection differs by API: full parser supports octal/decimal/hex, implicit conversion is hex-only, explicit conversion is decimal-or-`0x`-hex.

Dependencies/integration: delegates digit handling to `utstrsuppt.c` helpers and temporarily overrides `acpi_gbl_integer_bit_width` to force 64-bit parsing in `acpi_ut_strtoul64`. This is consumed by iASL, interpreter coercions, debugger input, and some table-address parsing.

Risks: `acpi_ut_strtoul64` mutates a global width variable during conversion, so it assumes no concurrent conflicting use. Runtime implicit/explicit converters intentionally ignore overflow/status and truncate per ACPICA policy, which matters for callers expecting strict validation.

Study notes: the three entry points embody different ACPI semantic layers; do not treat them as interchangeable just because all return integers.

## `sources/bpf-next/drivers/acpi/acpica/uttrack.c`
Purpose: debug-only allocation tracking, leak reporting, and tracked-memory wrappers for ACPICA.

Important symbols/configuration: compiled only with `ACPI_DBG_TRACK_ALLOCATIONS`; core APIs `acpi_ut_create_list`, `acpi_ut_allocate_and_track`, `acpi_ut_allocate_zeroed_and_track`, `acpi_ut_free_and_track`, `acpi_ut_dump_allocation_info`, `acpi_ut_dump_allocations`; internal list management via `acpi_ut_find_allocation`, `acpi_ut_track_allocation`, `acpi_ut_remove_allocation`.

Dependencies/integration: uses global memory-tracking structures like `acpi_gbl_global_list`, mutex `ACPI_MTX_MEMORY`, descriptor-name/type helpers, and `acpi_ut_safe_strncpy`. Tracks allocations in an address-ordered doubly linked list.

Risks: expensive linear tracking is debug-oriented and not intended for hot paths. `acpi_ut_remove_allocation` unlinks without first validating that the block is actually present in the list, so corruption/double-free diagnostics depend on earlier invariants and list integrity.

Study notes: freed user space is poisoned with `0xEA`, useful when reading follow-on dumps. Leak dump output distinguishes operand/parser/named descriptors when sizes match expected structs.

## `sources/bpf-next/drivers/acpi/acpica/utuuid.c`
Purpose: converts between 36-character UUID strings and 16-byte UUID buffers for ACPICA tools/apps.

Important symbols/configuration: `acpi_gbl_map_to_uuid_offset[]` encodes the byte-order mapping; conversion functions are `acpi_ut_convert_string_to_uuid` and `acpi_ut_convert_uuid_to_string`. File is only built for compiler/exec/help applications.

Dependencies/integration: uses `acpi_ut_ascii_char_to_hex` and `acpi_ut_hex_to_ascii_char`, plus UUID layout constants such as `UUID_BUFFER_LENGTH`, `UUID_HYPHEN*_OFFSET`, and `UUID_STRING_LENGTH`.

Risks: `acpi_ut_convert_string_to_uuid` assumes the input is a correctly formatted 36-byte UUID and performs no validation. Reverse conversion validates only non-NULL pointers, not buffer sizes.

Study notes: the mapping matches ACPI `to_UUID` byte ordering rather than naïve left-to-right hex parsing.

## `sources/bpf-next/drivers/acpi/acpica/utxface.c`
Purpose: external ACPICA utility interface layer, exporting subsystem lifecycle, cache purging, `_OSI` list management, AML mutex access support, address-range checks, and `_PLD` decoding.

Important symbols/configuration: exported `acpi_terminate`, `acpi_purge_cached_objects`, `acpi_install_interface`, `acpi_remove_interface`, `acpi_install_interface_handler`, `acpi_update_interfaces`, `acpi_check_address_range`, `acpi_decode_pld_buffer`; some older/future APIs are under `ACPI_FUTURE_USAGE`.

Dependencies/integration: wraps internal helpers from `utmutex.c`, `utosi.c`, namespace/address-range code, cache objects, and PLD bitfield macros. Uses `ACPI_EXPORT_SYMBOL*` to publish interfaces to the kernel.

Risks: `_OSI` operations depend on caller-visible mutable global policy, so install/remove/update calls can change AML behavior after initialization. `acpi_decode_pld_buffer` trusts fixed `_PLD` DWord layouts and only validates minimum buffer length.

Study notes: `_PLD` decoding is a purely structural unpacker from bit-packed ACPI buffers into `struct acpi_pld_info`. This file is the main exported boundary for several internal utility subsystems.

## `sources/bpf-next/drivers/acpi/acpica/utxferror.c`
Purpose: exported ACPICA error/warning/info print frontends with consistent prefixes and status decoding.

Important symbols/configuration: when `ACPI_NO_ERROR_MESSAGES` is not set, exports `acpi_error`, `acpi_exception`, `acpi_warning`, `acpi_info`, `acpi_bios_error`, `acpi_bios_exception`, and `acpi_bios_warning`. Output macros such as `ACPI_MSG_ERROR`, `ACPI_MSG_WARNING`, and redirect/suffix macros shape formatting.

Dependencies/integration: delegates actual emission to `acpi_os_printf` / `acpi_os_vprintf` and `acpi_format_exception`. Used throughout ACPICA for user-visible diagnostics.

Risks: no rate limiting or deduplication here; flooding control must happen at call sites or lower layers. When messages are compiled out with `ACPI_NO_ERROR_MESSAGES`, callers lose these diagnostics entirely.

Study notes: exception variants special-case `AE_OK` to avoid printing a bogus decoded error string.

## `sources/bpf-next/drivers/acpi/acpica/utxfinit.c`
Purpose: exported ACPICA initialization sequencing for subsystem bring-up, hardware enablement, and device/object initialization.

Important symbols/configuration: `acpi_initialize_subsystem`, `acpi_enable_subsystem`, `acpi_initialize_objects`, each exported with `ACPI_EXPORT_SYMBOL_INIT`. Flags like `ACPI_NO_FACS_INIT`, `ACPI_NO_ACPI_ENABLE`, `ACPI_NO_EVENT_INIT`, `ACPI_NO_HANDLER_INIT`, `ACPI_NO_DEVICE_INIT`, and `ACPI_NO_ADDRESS_SPACE_INIT` gate stages.

Dependencies/integration: orchestrates OSL init, global init, mutex init, namespace root init, `_OSI` init, FACS mapping, ACPI mode switch, event init, SCI/global-lock handler install, namespace device init, and cache purging. Pulls in `acevents.h`, `acnamesp.h`, `actables.h`, and debug support.

Risks: initialization is multi-stage and stateful; a failure leaves earlier stages initialized, so higher layers need matching shutdown/error recovery discipline. Reduced-hardware builds compile out major enablement steps.

Study notes: `acpi_gbl_early_initialization` flips in `acpi_enable_subsystem`, and `ACPI_INITIALIZED_OK` is only set after `acpi_initialize_objects`.

## `sources/bpf-next/drivers/acpi/acpica/utxfmutex.c`
Purpose: external driver-facing access to AML mutex objects by handle/pathname.

Important symbols/configuration: static resolver `acpi_ut_get_mutex_object`; exported APIs `acpi_acquire_mutex` and `acpi_release_mutex`.

Dependencies/integration: uses namespace lookup via `acpi_get_handle`, node typing (`ACPI_TYPE_MUTEX`), attached-object retrieval via `acpi_ns_get_attached_object`, and then directly acquires/releases the underlying `mutex_obj->mutex.os_mutex`.

Risks: bypasses AML-level mutex semantics and interacts at the OSL mutex layer only; callers must understand this is for driver/AML coordination, not arbitrary interpreter state manipulation. Resolver accepts either `handle` or `pathname`, but not both null.

Study notes: failure modes cleanly distinguish bad path/type (`AE_TYPE`) from missing attached object (`AE_NULL_OBJECT`).

## `sources/bpf-next/drivers/acpi/apei/Kconfig`
Purpose: build-time configuration surface for APEI and its subfeatures.

Important symbols/configuration: top-level `ACPI_APEI`; subfeatures `ACPI_APEI_GHES`, `ACPI_APEI_PCIEAER`, `ACPI_APEI_SEA`, `ACPI_APEI_MEMORY_FAILURE`, `ACPI_APEI_EINJ`, `ACPI_APEI_EINJ_CXL`, `ACPI_APEI_GHES_NVIDIA`, `ACPI_APEI_ERST_DEBUG`. Dependencies pull in `PSTORE`, `UEFI_CPER`, `IRQ_WORK`, `GENERIC_ALLOCATOR`, `DEBUG_FS`, `CXL_BUS`, `PCIEAER`, and ARM64-specific `ARM_SDE_INTERFACE`.

Dependencies/integration: this file controls which APEI source objects in the sibling `Makefile` are compiled and whether feature-specific codepaths exist at all.

Risks: some options are `bool`, some `tristate`, and several are conditioned on other symbols with `<=` relationships for module/built-in consistency. GHES vendor and CXL injection support are explicitly platform/firmware dependent.

Study notes: `HAVE_ACPI_APEI` / `HAVE_ACPI_APEI_NMI` are capability plumbing symbols, while most user-visible choices hang off `ACPI_APEI`.

## `sources/bpf-next/drivers/acpi/apei/Makefile`
Purpose: object selection and composition for the APEI subsystem.

Important symbols/configuration: `obj-$(CONFIG_ACPI_APEI)` adds `apei.o`; `apei-y` aggregates `apei-base.o hest.o erst.o bert.o`; feature objects include `ghes.o`, `ghes_helpers.o`, `einj.o` with `einj-y := einj-core.o` and optional `einj-cxl.o`, `erst-dbg.o`, and `ghes-nvidia.o`. There is a compiler/KASAN workaround disabling `KASAN_SANITIZE_ghes.o` for certain clang test builds.

Dependencies/integration: maps directly to Kconfig symbols and expresses which sources become part of composite objects.

Risks: the clang/KASAN conditional is narrowly targeted and easy to miss when diagnosing GHES behavior differences between configs. `einj.o` is a multi-object aggregate, unlike the single-object entries around it.

Study notes: this file is the quickest way to see feature-to-object linkage before reading the implementation files.

## `sources/bpf-next/drivers/acpi/apei/apei-base.c`
Purpose: shared APEI infrastructure for ERST/EINJ action-table interpretation, generic-address register access, resource reservation, debugfs exposure, and `_OSC` setup.

Important symbols/configuration: interpreter APIs `apei_exec_ctx_init`, `apei_exec_read/write_register`, `apei_exec_read/write_register_value`, `apei_exec_noop`, `__apei_exec_run`, `apei_exec_pre_map_gars`, `apei_exec_post_unmap_gars`, `apei_exec_collect_resources`; resource APIs `apei_resources_add/sub/request/release/fini`; GAR accessors `apei_map_generic_address`, `apei_read`, `apei_write`; platform hooks `arch_apei_enable_cmcff`, `arch_apei_report_mem_error`, and `arch_apei_filter_addr`; `apei_osc_setup`.

Dependencies/integration: depends on ACPI/WHEA table structs, OSL memory/port accessors, Linux resource APIs, debugfs, ACPI NVS enumeration, and the internal contract in `apei-internal.h`. It is the common substrate underneath BERT/ERST/EINJ/GHES-style consumers.

Risks: interpreter correctness depends on firmware action tables being well-formed; invalid instruction indices and GAR descriptors are detected but still firmware-facing failure points. Resource merging/subtraction manipulates linked interval lists and is subtle around overlap/splitting behavior. `__apei_exec_run` supports instruction-pointer rewinds/gotos, so flow tracing is not linear.

Study notes: `apei_check_gar` is a key validator, including BIOS bug fixups for access width. `apei_resources_request` subtracts already-reserved, NVS, and arch-filtered regions before `request_mem_region`/`request_region`.

## `sources/bpf-next/drivers/acpi/apei/apei-internal.h`
Purpose: internal interface contract for APEI core and its submodules.

Important symbols/configuration: `struct apei_exec_ins_type`, `struct apei_exec_context`, execution helpers `apei_exec_run` / `apei_exec_run_optional`, register-access flag `APEI_EXEC_INS_ACCESS_REGISTER`, instruction return code `APEI_EXEC_SET_IP`, resource container `struct apei_resources`, inline `cper_estatus_len`, and forward declarations for EINJ/CXL helpers.

Dependencies/integration: shared by `apei-base.c`, `bert.c`, and presumably other APEI implementation files not shown. Pulls in Linux ACPI definitions and exposes weak arch hook prototypes.

Risks: this header encodes the interpreter ABI; changes to context fields, instruction semantics, or resource conventions will affect multiple tables/consumers. The inline `cper_estatus_len` assumes either raw-data or structured-data layout, with no extra validation.

Study notes: this is the right entry point for understanding APEI’s mini-interpreter model before reading individual tables/drivers.

## `sources/bpf-next/drivers/acpi/apei/bert.c`
Purpose: late-init support for the ACPI Boot Error Record Table, printing prior-boot CPER records and clearing their block-status fields after reporting.

Important symbols/configuration: `bert_print_all`, boot parameter handler `setup_bert_disable` for `bert_disable`, table validator `bert_check_table`, and init function `bert_init` registered via `late_initcall`. Output is capped by `ACPI_BERT_PRINT_MAX_RECORDS` and `ACPI_BERT_PRINT_MAX_LEN`.

Dependencies/integration: consumes ACPI BERT table via `acpi_get_table`, reserves its physical region with APEI resource helpers, maps it with `ioremap_cache`, and decodes records using CPER helpers like `cper_estatus_len`, `cper_estatus_check`, and `cper_estatus_print`.

Risks: deliberately prints only a bounded subset to avoid console spam; remaining data is left to sysfs consumers. It mutates firmware-provided error status blocks by zeroing `block_status` after print, matching one-time-polled semantics but making repeated inspection from the same mapped content impossible.

Study notes: init exits quietly when ACPI is disabled, BERT is absent, or boot param disables it. The control flow is a good example of APEI resource acquisition/release around a table-specific consumer.
