## `sources/bpf-next/drivers/acpi/acpica/acpredef.h`
- Purpose: declares ACPICA’s predefined-name metadata, especially argument/return contracts for ACPI reserved methods and package-return schemas.
- Important symbols: `enum acpi_return_package_types`, packed argument macros like `METHOD_1ARGS`..`METHOD_5ARGS`, `METHOD_GET_ARG_COUNT`, `METHOD_GET_NEXT_TYPE`, and `PACKAGE_INFO(...)` for embedding package-shape metadata adjacent to a method entry.
- Configuration/integration: when `ACPI_CREATE_PREDEFINED_TABLE` is set, this header emits `acpi_gbl_predefined_methods[]`; with `ACPI_CREATE_RESOURCE_TABLE && ACPI_APPLICATION`, it also emits `acpi_gbl_resource_names[]` and `acpi_gbl_scope_names[]`. Otherwise it provides `extern` declarations, so the header is both definition source and interface.
- Dependencies: relies on ACPICA types/macros such as `u16`, `ACPI_RTYPE_*`, `ACPI_TYPE_*`, and `union acpi_predefined_info`, so it feeds the evaluator, repair logic, compiler, and help/debug tooling.
- Risks/study notes: this file is specification-heavy and encoding-dense; method arguments are bit-packed into 16 bits, so type/order mistakes are easy. Comments explicitly document firmware quirks (`_PRT`, `_Sx_`, `_WAK`), which is useful context for why some entries deliberately accept broader-than-spec shapes.

## `sources/bpf-next/drivers/acpi/acpica/acresrc.h`
- Purpose: central interface for ACPICA resource-manager code that converts between raw AML resource descriptors and internal `struct acpi_resource` forms, plus debug dump support.
- Important symbols: packed descriptor-table entry types `struct acpi_rsconvert_info` and `struct acpi_rsdump_info`; conversion opcode enums `ACPI_RSCONVERT_OPCODES` and `ACPI_RSDUMP_OPCODES`; helper macros `ACPI_RSC_TABLE_SIZE`, `ACPI_RS_OFFSET`, `AML_OFFSET`.
- Configuration/integration: includes `amlresrc.h`, conditionally packs structs with `#pragma pack(1)`, and exposes dispatch tables such as `acpi_gbl_set_resource_dispatch[]`, `acpi_gbl_get_resource_dispatch[]`, dump tables, and per-resource conversion arrays (`acpi_rs_convert_gpio[]`, `acpi_rs_get_irq[]`, etc.).
- Dependencies: tightly coupled to AML descriptor layouts (`union aml_resource`), ACPICA namespace/evaluation objects, and debugger-only dump code under `ACPI_DEBUGGER` / `ACPI_DEBUG_OUTPUT`.
- Risks/study notes: conversion correctness depends on exact offsets and opcode-table interpretation. The conditional packing note matters because these structs are metadata, not performance-critical data paths; misalignment or compiler packed-pointer limitations can silently break table-driven conversions.

## `sources/bpf-next/drivers/acpi/acpica/acstruct.h`
- Purpose: defines key ACPICA internal runtime structs for parser/interpreter execution, especially method walking and object evaluation state.
- Important symbols: `struct acpi_walk_state` is the main execution context, holding parser state, operand/result stacks, locals/args, current AML position, callbacks, and method metadata. Other notable structs are `acpi_init_walk_info`, `acpi_evaluate_info`, `acpi_device_walk_info`, and `union acpi_aml_operands`.
- Integration role: this is glue between parser, namespace, interpreter, and debugger. For example, `acpi_evaluate_info` carries node resolution, predefined-name metadata, return-object tracking, and flags such as `ACPI_IGNORE_RETURN_VALUE`.
- Dependencies: references many ACPICA core types (`acpi_namespace_node`, `acpi_parse_state`, `acpi_operand_object`, `acpi_generic_state`, `acpi_thread_state`, predefined info tables).
- Risks/study notes: `acpi_walk_state` is pointer-heavy and lifetime-sensitive; many fields are reused across parse/load/execute phases. Understanding which fields are valid only during method execution versus table load is important before changing traversal or debugger code.

## `sources/bpf-next/drivers/acpi/acpica/actables.h`
- Purpose: public internal interface for ACPICA table discovery, validation, installation, loading, unloading, and owner-ID management.
- Important symbols: root-pointer helpers (`acpi_tb_get_rsdp_length`, `acpi_tb_validate_rsdp`, `acpi_tb_scan_memory_for_rsdp`), table lifecycle APIs (`acpi_tb_install_standard_table`, `acpi_tb_load_table`, `acpi_tb_unload_table`, `acpi_tb_delete_namespace_by_owner`), and FADT-specific hooks (`acpi_tb_parse_fadt`, `acpi_tb_create_local_fadt`).
- Integration role: this is the table manager boundary used by table parsing, namespace population, debugger table display, and override/install flows.
- Dependencies: requires core table structs like `acpi_table_desc`, `acpi_table_header`, `acpi_table_rsdp`, and namespace nodes.
- Risks/study notes: load-state and ownership bookkeeping are split across several helpers (`is_table_loaded`, owner ID allocation/release, invalidate/release). Changes here affect both physical/virtual origin handling and namespace lifetime.

## `sources/bpf-next/drivers/acpi/acpica/acutils.h`
- Purpose: umbrella header for subsystem-wide utility APIs: checksuming, string/integer conversion, object copy/create/delete, evaluation helpers, locking, resource walking, error reporting, and more.
- Important symbols/config: message redirection macros for iASL (`ACPI_MSG_REDIRECT_BEGIN/END`), common prefixes (`ACPI_MSG_ERROR`, `ACPI_MSG_BIOS_WARNING`), callback typedefs (`acpi_walk_aml_callback`, `acpi_pkg_callback`), and a very large set of `acpi_ut_*` entry points.
- Integration role: this file is the shared utility surface for nearly every ACPICA subsystem, including debugger, compiler, evaluator, resource manager, table manager, and namespace logic.
- Dependencies: exports interfaces over internal objects, namespace nodes, walk states, buffers, exceptions, resource descriptors, UUID helpers, and OS abstraction services.
- Risks/study notes: this is a high-coupling header. Many functions are compile-time gated (`ACPI_DEBUG_OUTPUT`, `ACPI_ASL_COMPILER`, `ACPI_APPLICATION`, `ACPI_DBG_TRACK_ALLOCATIONS`), so behavior and available interfaces vary by build. The breadth makes it a useful map of subsystem services but also a likely place for unintended dependency spread.

## `sources/bpf-next/drivers/acpi/acpica/amlcode.h`
- Purpose: canonical AML opcode/argument/flag definitions derived from the ACPI spec, used by parser, interpreter, disassembler, and compiler.
- Important symbols: primary and extended opcode constants (`AML_NAME_OP`, `AML_METHOD_OP`, `AML_REGION_OP`, etc.), parser arg encodings (`ARGP_*`), interpreter arg encodings (`ARGI_*`), opcode flags (`AML_HAS_RETVAL`, `AML_CREATE`, `AML_NO_OPERAND_RESOLVE`), opcode classes/types, field flag masks, and `AML_METHOD_*` bit definitions.
- Integration role: supplies the numeric contract that dispatch tables and parser/interpreter logic depend on. Internal pseudo-opcodes like `AML_INT_METHODCALL_OP` let ACPICA represent non-literal parse/interpreter constructs.
- Dependencies: largely standalone constants, but consumers must align these values with opcode info tables elsewhere.
- Risks/study notes: comments explicitly say opcode type values are used in dispatch tables and must not change independently. Also note the packed 5-bit arg-type encoding in `u32 arg_types`; that explains many bitfield shifts elsewhere in the interpreter.

## `sources/bpf-next/drivers/acpi/acpica/amlresrc.h`
- Purpose: defines AML resource descriptor tags and packed C overlays for raw AML resource templates.
- Important symbols: resource tag name macros (`ACPI_RESTAG_*`), default small descriptor sizes, packed small/large descriptor structs (`aml_resource_irq`, `aml_resource_address64`, `aml_resource_gpio`, serial bus descriptors, pin/clock descriptors), and `union aml_resource`.
- Integration role: foundational ABI/layout header for resource parsing and generation; `acresrc.h` conversion code uses these structs as exact byte overlays on AML buffers.
- Dependencies: uses `#pragma pack(1)`, ACPICA integer types, `ACPI_FLEX_ARRAY`, and parser/node types for helper interfaces like `mp_save_gpio_info`.
- Risks/study notes: many descriptors have optional trailing payloads indicated only by offsets/lengths in the fixed header. Revision constants (`AML_RESOURCE_*_REVISION`) matter because consumers must interpret the same binary layout differently across ACPI versions.

## `sources/bpf-next/drivers/acpi/acpica/dbcmds.c`
- Purpose: implements miscellaneous AML debugger commands for namespace lookup, sleep simulation, table display/unload, notifications, OSI interface inspection, resource dumping, GED/GPE/SCI simulation, and method tracing.
- Important symbols: `acpi_db_convert_to_node`, `acpi_db_sleep`, `acpi_db_display_table_info`, `acpi_db_send_notify`, `acpi_db_display_template`, `acpi_db_display_resources`, `acpi_db_generate_interrupt`, `acpi_db_generate_gpe`, `acpi_db_trace`.
- Dependencies/integration: pulls in common ACPICA core, events, debugger, namespace, resource, and table APIs. Resource-oriented paths exercise both evaluation and round-trip conversion (`acpi_dm_test_resource_conversion` compares original AML against reconstructed AML).
- Risks: `acpi_db_convert_to_node` accepts raw hexadecimal addresses and only does readability/descriptor-type checks, so debugger misuse can still wander into bad objects. Many paths reuse global debugger buffers and redirect debug output state globally.
- Study notes: the resource comparison helper is a good entry point for understanding ACPICA’s AML-resource round-trip expectations, especially descriptor-by-descriptor length/data comparisons and handling of `_CRS`, `_PRS`, `_PRT`, `_AEI`.

## `sources/bpf-next/drivers/acpi/acpica/dbconvert.c`
- Purpose: debugger-side conversion between command-line tokens and external `union acpi_object` values, plus `_PLD` encode/decode test helpers.
- Important symbols: `acpi_db_hex_char_to_value`, `acpi_db_convert_to_buffer`, `acpi_db_convert_to_package`, `acpi_db_convert_to_object`, `acpi_db_encode_pld_buffer`, `acpi_db_dump_pld_buffer`.
- Dependencies/integration: uses tokenizer output from `dbinput.c`, numeric conversion from `acpi_ut_strtoul64`, ACPICA allocation/free helpers, and PLD packing macros / `acpi_decode_pld_buffer`.
- Risks: package parsing is bounded by `DB_DEFAULT_PKG_ELEMENTS` (33 allocated slots, loop uses `-1`), so debugger input beyond that is truncated by design. Buffer parsing assumes pairs of hex digits separated by spaces/commas and does not handle escape syntax.
- Study notes: `_PLD` support is effectively a self-check harness: decode firmware buffer, re-encode it, compare bytes, then print decoded fields. That makes it useful for validating PLD macro semantics.

## `sources/bpf-next/drivers/acpi/acpica/dbdisply.c`
- Purpose: debugger display/introspection commands for raw objects, parser ops, currently executing method state, result stacks, GPE structures, and installed handlers.
- Important symbols: `acpi_db_decode_and_display_object`, `acpi_db_display_method_info`, `acpi_db_display_locals`, `acpi_db_display_results`, `acpi_db_display_calling_tree`, `acpi_db_display_gpes`, `acpi_db_display_handlers`.
- Dependencies/integration: ties together namespace lookup, parser opcode info (`acpi_ps_get_opcode_info`), interpreter walk state access, executor dump helpers, event/GPE internals, and handler lists.
- Risks: many commands accept raw addresses and dump memory if the descriptor type is unknown; safety depends on `acpi_os_readable`. The method-info walk counts from parse-tree topology, so incorrect parent/next links would skew debugger output.
- Study notes: the GPE and handler displays provide a good map of ACPICA event plumbing, including how dispatch type bits in `gpe_event_info->flags` determine method, handler, notify-list, or raw-handler behavior.

## `sources/bpf-next/drivers/acpi/acpica/dbexec.c`
- Purpose: executes methods/objects from the debugger, including foreground evaluation, background execution, and multi-threaded stress execution.
- Important symbols: `acpi_db_execute`, `acpi_db_execute_method`, `acpi_db_execute_setup`, `acpi_db_create_execution_thread`, `acpi_db_create_execution_threads`, `acpi_db_delete_objects`.
- Dependencies/integration: relies on command-token conversion (`acpi_db_convert_to_object`), namespace handle lookup, `acpi_evaluate_object`, debugger output routing, and OS semaphore/thread primitives.
- Risks: method execution state is global (`acpi_gbl_db_method_info`, `acpi_gbl_method_executing`, `acpi_gbl_cm_single_step`), so concurrency is carefully serialized in some places but still debugger-global. Background/threaded runs also funnel return buffers through the fixed debugger buffer in `acpi_db_execute_method`, making this code unsuitable as a general concurrent evaluation pattern.
- Study notes: `acpi_db_execute_setup` shows how debugger names are normalized against the current scope. The threaded path is mainly a test harness; it auto-injects integer arguments representing thread count, thread ID, and thread index.

## `sources/bpf-next/drivers/acpi/acpica/dbfileio.c`
- Purpose: user-space debugger file I/O helpers for redirecting debug output to a file and loading ACPI tables from files.
- Important symbols: `acpi_db_close_debug_file`, `acpi_db_open_debug_file`, `acpi_db_load_tables`.
- Configuration/integration: compiled only under `ACPI_APPLICATION`; debug-file commands additionally require `ACPI_DEBUGGER`. Table loading iterates a `struct acpi_new_table_desc` list and calls `acpi_load_table`.
- Dependencies: standard C file I/O via `fopen`/`fclose` in application builds, ACPICA table loader, and safe string copy helper for the saved debug filename.
- Risks/study notes: this is explicitly not for ring-0 use. `acpi_db_load_tables` stops on first failed install, so partial-load scenarios remain partially applied; that is fine for debugger tooling but important when reading failure behavior.

## `sources/bpf-next/drivers/acpi/acpica/dbhistry.c`
- Purpose: maintains debugger command history in a fixed-size circular buffer.
- Important symbols: `HISTORY_SIZE` (40), `HISTORY_INFO`, and the APIs `acpi_db_add_to_history`, `acpi_db_display_history`, `acpi_db_get_from_history`, `acpi_db_get_history_by_index`.
- Integration role: `dbinput.c` records parsed commands here and replays entries via `!` / `!!`.
- Risks: memory for each slot is manually reused/reallocated; there is no locking, so this assumes single-threaded command input. `acpi_db_get_history_by_index` prints `history_index` on failure instead of the requested `cmd_num`, which makes the error message misleading.
- Study notes: the circular-buffer bookkeeping is simple: `lo_history` tracks oldest valid slot, `next_history_index` the overwrite point, and `cmd_num` is a monotonically increasing external identifier.

## `sources/bpf-next/drivers/acpi/acpica/dbinput.c`
- Purpose: command-line front-end for the AML debugger: tokenization, help text, command matching, dispatch, and the interactive command loop.
- Important symbols/config: command enum `acpi_ex_debugger_commands`, `acpi_gbl_db_commands[]` with per-command minimum args, `acpi_gbl_db_command_help[]`, tokenizer `acpi_db_get_next_token`, dispatcher `acpi_db_command_dispatch`, and loop `acpi_db_user_commands`.
- Dependencies/integration: routes into nearly every debugger subsystem (`dbcmds`, `dbexec`, display/statistics helpers, disassembler, file I/O, hardware simulation). Command availability is heavily build-gated with `ACPI_APPLICATION`, `ACPI_DISASSEMBLER`, and reduced-hardware conditionals.
- Risks: command matching uses prefix matching against the command table, so abbreviations resolve to the first matching entry in table order. Tokenization is destructive and simple: quoted strings, buffers `(...)`, field units `{...}`, and packages `[...]` are supported, but there is no escape syntax and malformed nesting can bleed through.
- Study notes: this file is the best map of debugger surface area. The help table also reveals intended UX and which commands are debugger-only test hooks versus general namespace/evaluation tools.
