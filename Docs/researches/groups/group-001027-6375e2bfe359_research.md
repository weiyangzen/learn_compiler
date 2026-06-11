## `sources/bpf-next/drivers/acpi/acpica/rsaddr.c`
Purpose: defines table-driven conversions for ACPI address resource descriptors (`Address16/32/64`, `ExtendedAddress64`) plus shared flag handling for address-class resources.

Important symbols/configuration:
- `acpi_rs_convert_address16/32/64`, `acpi_rs_convert_ext_address64`: `acpi_rsconvert_info` programs describing AML<->internal field moves.
- `acpi_rs_convert_general_flags`, `acpi_rs_convert_mem_flags`, `acpi_rs_convert_io_flags`: shared decoding/encoding of general and type-specific flag bytes.
- `acpi_rs_get_address_common`, `acpi_rs_set_address_common`: runtime helpers that apply the shared flag tables.

Dependencies:
- Relies on conversion engine opcodes/macros from `acresrc.h` and implementations in `rsmisc.c`.
- Uses AML/internal struct layouts from ACPICA headers.

Integration role:
- This is the core normalization layer for address descriptors. `rslist.c`/`rsmisc.c` invoke these tables during AML stream conversion; `rsdump*.c` later interprets the same fields for debugging.

Risks:
- Resource-type validation is narrow and encoded manually in `acpi_rs_get_address_common`; unsupported or future type values could be rejected here first.
- Extended address conversion does not process optional `resource_source`, unlike non-extended address forms visible here.

Study notes:
- The repeated `MOVE16/32/64` blocks show ACPICA’s pattern: contiguous field runs are copied as a batch, while flags/options are handled by dedicated opcodes.
- Generic resource types fall back to raw `type_specific` byte copy.

## `sources/bpf-next/drivers/acpi/acpica/rscalc.c`
Purpose: computes required buffer sizes for converting between AML resource streams, internal `struct acpi_resource` lists, and PCI routing table outputs.

Important symbols/configuration:
- `acpi_rs_get_aml_length`: sizes AML output from an internal resource list.
- `acpi_rs_get_list_length`: sizes internal resource-list storage from an AML byte stream.
- `acpi_rs_get_pci_routing_table_length`: sizes `_PRT` output structures.
- Helpers: `acpi_rs_count_set_bits`, `acpi_rs_struct_option_length`, `acpi_rs_stream_option_length`.

Dependencies:
- Uses size/dispatch metadata from `rsinfo.c` globals such as `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, serial-bus size tables.
- Uses AML validators/parsers like `acpi_ut_validate_resource`, `acpi_ut_get_resource_length`, `acpi_ut_get_descriptor_length`.
- Uses namespace pathname sizing via `acpi_ns_get_pathname_length`.

Integration role:
- Preflight allocator for `rscreate.c` and resource walking paths. Prevents under-allocation before actual conversion.

Risks:
- Logic is resource-type specific and long; adding a new descriptor requires updates here or size calculations drift from converters.
- Several calculations depend on offsets/lengths embedded in AML payloads; malformed but superficially valid descriptors could stress these paths.
- Serial-bus sizing assumes subtype indexes are valid once parsed.

Study notes:
- Alignment is a first-class concern: internal descriptor sizes are rounded to native word size, `_PRT` entries to 64-bit alignment.
- Optional trailing strings/vendor blobs are accounted for differently depending on whether conversion direction is stream->list or list->stream.

## `sources/bpf-next/drivers/acpi/acpica/rscreate.c`
Purpose: allocates and builds concrete resource outputs: internal resource lists from AML buffers, PCI routing tables from package objects, and AML buffers from internal resource lists.

Important symbols/configuration:
- `acpi_buffer_to_resource`: convenience AML-buffer to newly allocated resource list.
- `acpi_rs_create_resource_list`: fills caller buffer with parsed resources from `_CRS/_PRS`-style AML.
- `acpi_rs_create_pci_routing_table`: materializes `_PRT` package data into `struct acpi_pci_routing_table` entries.
- `acpi_rs_create_aml_resources`: serializes a resource list for `_SRS`.

Dependencies:
- Uses length calculators from `rscalc.c`.
- Uses walkers/converters from `rslist.c`.
- Uses namespace pathname expansion via `acpi_ns_handle_to_pathname`.
- Buffer management via `acpi_ut_initialize_buffer`.

Integration role:
- This is the construction layer used by public API wrappers in `rsutils.c`/`rsxface.c`.

Risks:
- `_PRT` conversion is strict about object types and package size; malformed firmware data returns hard errors.
- Buffer advancement in `_PRT` creation depends on previously written `user_prt->length`, so corruption there would cascade.
- `acpi_buffer_to_resource` tolerates missing end-tag, while other paths may require it; callers need to know the contract difference.

Study notes:
- `_PRT` handling supports source as reference, string, or integer-null sentinel; that flexibility matters when reading firmware quirks.
- AML/resource conversion is always two-phase: size calculation, then actual walk/transform.

## `sources/bpf-next/drivers/acpi/acpica/rsdump.c`
Purpose: debugger-only pretty-printer for internal ACPI resource descriptors and PCI routing tables.

Important symbols/configuration:
- Public debug helpers under `#ifdef ACPI_DEBUGGER`: `acpi_rs_dump_resource_list`, `acpi_rs_dump_irq_list`.
- Core interpreter: `acpi_rs_dump_descriptor`.
- Output helpers: `acpi_rs_out_*`, list dumpers, `acpi_rs_dump_resource_source`, `acpi_rs_dump_resource_label`, `acpi_rs_dump_address_common`.

Dependencies:
- Consumes dump-table metadata from `rsdumpinfo.c`.
- Uses ACPICA debug gating (`ACPI_IS_DEBUG_ENABLED`) and print APIs.

Integration role:
- Pure observability. It maps internal structs to human-readable output by interpreting `acpi_rsdump_info` tables.

Risks:
- Debug tables and struct layouts must stay synchronized; stale offsets would produce misleading dumps.
- `previous_target` carries implicit state between dump opcodes for list lengths; dump-table ordering is therefore semantic, not cosmetic.

Study notes:
- Address resources are printed in two stages: type-specific address flags first, then general flags.
- Resource source printing suppresses output when index is `0xFF`, but prints `"[Not Specified]"` for missing strings in other cases.

## `sources/bpf-next/drivers/acpi/acpica/rsdumpinfo.c`
Purpose: static metadata tables that describe how each resource or `_PRT` structure should be displayed by debugger/disassembler code.

Important symbols/configuration:
- `acpi_rs_dump_*` arrays per resource class.
- Shared macro tables like `ACPI_RS_DUMP_COMMON_SERIAL_BUS`.
- Offset helpers `ACPI_RSD_OFFSET`, `ACPI_PRT_OFFSET`.

Dependencies:
- Used by `rsdump.c` and dispatch tables in `rsinfo.c`.
- References many decode-string globals such as `acpi_gbl_he_decode`, `acpi_gbl_sbt_decode`, etc.

Integration role:
- Declarative schema for debug rendering. It centralizes field order, labels, and enum decoders.

Risks:
- This file is effectively ABI-sensitive to internal struct layouts; any field renames/reordering require table maintenance.
- First entry in every table encodes table length, so accidental edits to entry order or count break dumping.

Study notes:
- Tables cover both classic descriptors and newer GPIO/pin/serial-bus resources, showing ACPICA’s consistent table-driven design across generations.
- For serial buses, common fields are macro-expanded to keep subtype tables aligned.

## `sources/bpf-next/drivers/acpi/acpica/rsinfo.c`
Purpose: central registry of resource conversion dispatch tables and descriptor size metadata.

Important symbols/configuration:
- `acpi_gbl_set_resource_dispatch`, `acpi_gbl_get_resource_dispatch`: top-level AML<->resource conversion dispatch.
- `acpi_gbl_convert_resource_serial_bus_dispatch`: subtype dispatch for serial-bus resources.
- Debug-only dispatch: `acpi_gbl_dump_resource_dispatch`, `acpi_gbl_dump_serial_bus_dispatch`.
- Size tables: `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, `acpi_gbl_aml_resource_serial_bus_sizes`, `acpi_gbl_resource_struct_serial_bus_sizes`.

Dependencies:
- Depends on conversion arrays defined across `rsaddr.c`, `rsio.c`, `rsirq.c`, `rsmemory.c`, `rsserial.c`.
- Consumed by `rslist.c`, `rscalc.c`, and debug code.

Integration role:
- Single place that binds resource type IDs and AML descriptor names to concrete converter tables and nominal sizes.

Risks:
- Every new resource type must be added consistently to multiple arrays; omission creates mismatched conversion, sizing, or debug coverage.
- `NULL` entries are intentional for reserved or subtype-dispatched types; callers must special-case them correctly.

Study notes:
- The file documents ACPICA’s indexing model: internal arrays are keyed by `acpi_resource_type`, AML descriptor arrays by small/large descriptor encoding.
- Serial bus is the main exception to direct dispatch and goes through a subtype table.

## `sources/bpf-next/drivers/acpi/acpica/rsio.c`
Purpose: conversion tables for I/O, fixed I/O, generic register, end-dependent, end-tag, and start-dependent-function descriptors.

Important symbols/configuration:
- `acpi_rs_convert_io`, `acpi_rs_convert_fixed_io`, `acpi_rs_convert_generic_reg`.
- `acpi_rs_convert_end_dpf`, `acpi_rs_convert_end_tag`.
- `acpi_rs_get_start_dpf`, `acpi_rs_set_start_dpf`: asymmetric handling for optional priority flag byte.

Dependencies:
- Executed by generic conversion engine in `rsmisc.c`.
- Resource type IDs/AML names wired through `rsinfo.c`.

Integration role:
- Handles several foundational small/large resource forms plus the descriptor terminators used by list walkers.

Risks:
- Start-dependent-function conversion has optimization paths for omitting the flag byte; correctness depends on descriptor length and default priority semantics matching spec expectations.
- End-tag setup hardcodes checksum behavior to zero on output.

Study notes:
- `INITGET`/`INITSET` plus `EXIT_EQ/EXIT_NE` opcodes show how control flow is embedded in conversion tables, not handwritten per descriptor.
- Generic register conversion is straightforward and a good starting example of the table format.

## `sources/bpf-next/drivers/acpi/acpica/rsirq.c`
Purpose: conversion tables for IRQ, extended IRQ, DMA, and fixed DMA descriptors.

Important symbols/configuration:
- `acpi_rs_get_irq`, `acpi_rs_set_irq`: classic IRQ descriptor handling, including optional flags-byte optimization.
- `acpi_rs_convert_ext_irq`: extended IRQ with interrupt count/table and optional resource source.
- `acpi_rs_convert_dma`, `acpi_rs_convert_fixed_dma`.

Dependencies:
- Bitmask encode/decode helpers from `rsutils.c`.
- Generic conversion interpreter from `rsmisc.c`.

Integration role:
- Translates compact AML IRQ/DMA encodings into explicit interrupt/channel arrays in internal resource structures.

Risks:
- IRQ and DMA correctness relies on bitmask conversion; out-of-range list values are not visibly checked here before encoding.
- Extended IRQ sizing assumes at least one interrupt in tables elsewhere; validation is mostly external/commented in `rsmisc.c`.
- Descriptor-length optimization may emit shorter AML forms only when flags match default spec values.

Study notes:
- Compare `BITMASK16` vs `COUNT`/`MOVE32`: classic IRQ uses compressed mask encoding, extended IRQ stores full `u32` interrupt entries.
- Commented-out historical validation in `rsmisc.c` hints these descriptors are spec-sensitive.

## `sources/bpf-next/drivers/acpi/acpica/rslist.c`
Purpose: list walkers that bridge between raw AML resource streams and internal linked resource lists.

Important symbols/configuration:
- `acpi_rs_convert_aml_to_resources`: callback for AML walking, selecting the proper get-conversion table per descriptor.
- `acpi_rs_convert_resources_to_aml`: walks internal list and emits AML descriptors.

Dependencies:
- Dispatch/size metadata from `rsinfo.c`.
- Core conversion routines from `rsmisc.c`.
- AML validation helpers from ACPICA utilities.

Integration role:
- This is the operational glue layer between walkers and table-driven converters. `rscreate.c` uses it for actual transformations after sizing.

Risks:
- Unsupported/invalid serial-bus subtype yields `NULL` dispatch and fails conversion.
- Internal list walking trusts `resource->length`; zero-length resource is explicitly fatal to avoid infinite loops.
- AML emission stops only at `END_TAG`; malformed internal lists missing it return `AE_AML_NO_RESOURCE_END_TAG`.

Study notes:
- The callback model lets ACPICA reuse a generic AML descriptor walker while centralizing per-descriptor translation here.
- Misalignment is warned about on AML->resource output because internal structs must be word-aligned on some architectures.

## `sources/bpf-next/drivers/acpi/acpica/rsmemory.c`
Purpose: conversion tables for memory descriptors and vendor-defined resources.

Important symbols/configuration:
- `acpi_rs_convert_memory24`, `acpi_rs_convert_memory32`, `acpi_rs_convert_fixed_memory32`.
- `acpi_rs_get_vendor_small`, `acpi_rs_get_vendor_large`, `acpi_rs_set_vendor`.

Dependencies:
- Uses generic converter engine in `rsmisc.c`.
- Vendor sizing policy is mirrored in `rscalc.c` and dispatch in `rsinfo.c`.

Integration role:
- Covers classic memory ranges plus vendor payload descriptors that carry arbitrary bytes and later support UUID-based querying in `rsxface.c`.

Risks:
- Vendor descriptor emission switches small vs large form solely on `byte_length > 7`; all code using vendor resources must preserve length accurately.
- Vendor payload is opaque here; no schema validation beyond byte count.

Study notes:
- Vendor get-converters differ only by AML header size; data handling is otherwise identical.
- Memory descriptors are some of the simplest examples of a flag bit plus contiguous numeric range fields.

## `sources/bpf-next/drivers/acpi/acpica/rsmisc.c`
Purpose: generic interpreter for `acpi_rsconvert_info` programs, implementing AML->resource and resource->AML conversion opcodes.

Important symbols/configuration:
- `acpi_rs_convert_aml_to_resource`
- `acpi_rs_convert_resource_to_aml`
- Macro aliases at top (`INIT_RESOURCE_TYPE`, `COMPARE_OPCODE`, etc.) clarify field reuse within `acpi_rsconvert_info`.

Dependencies:
- Heavy use of helpers in `rsutils.c` (`acpi_rs_move_data`, resource-source handling, bitmask encode/decode).
- Shared address handlers from `rsaddr.c`.

Integration role:
- This is the core execution engine for almost every resource conversion table in the subset.

Risks:
- The opcode interpreter is dense and stateful (`item_count`, `flags_mode`, `aml_length`); subtle table mistakes can corrupt lengths or pointers.
- Many cases trust offsets embedded in AML descriptors for GPIO/serial variable data placement.
- Several prior validation checks are present only in `#if 0`, so enforcement may rely on callers or external AML validation.

Study notes:
- ACPICA avoids per-resource handwritten converters by encoding moves, counts, exits, and optional-field logic in tables.
- `flags_mode` suppresses final length rounding for shared flag-only helper tables, which is a key detail for nested conversions.

## `sources/bpf-next/drivers/acpi/acpica/rsserial.c`
Purpose: conversion tables for GPIO, clock input, pin-function/config/group descriptors, pin-group function/config, and serial-bus subtypes (I2C/SPI/UART/CSI2).

Important symbols/configuration:
- `acpi_rs_convert_gpio`, `acpi_rs_convert_clock_input`.
- `acpi_rs_convert_pin_function`, `acpi_rs_convert_pin_config`, `acpi_rs_convert_pin_group`, `acpi_rs_convert_pin_group_function`, `acpi_rs_convert_pin_group_config`.
- Serial-bus subtype tables: `acpi_rs_convert_i2c_serial_bus`, `...spi...`, `...uart...`, `...csi2...`.

Dependencies:
- Variable-length handling uses specialized opcodes implemented in `rsmisc.c` and data movers in `rsutils.c`.
- Dispatch via subtype tables in `rsinfo.c`.

Integration role:
- Extends ACPICA resource support to modern firmware descriptors with embedded offset tables, optional strings, vendor blobs, and subtype-specific fields.

Risks:
- These descriptors depend heavily on internal AML offsets (`pin_table_offset`, `vendor_offset`, `res_source_offset`, `type_data_length`); malformed firmware can produce complex failure modes.
- GPIO conversion reuses `int_flags` bits differently depending on connection semantics, so interpreting mixed fields requires care.
- Serial-bus common/type-specific split means subtype tables must stay consistent with common struct layout.

Study notes:
- GPIO-style opcodes are reused for several pin descriptors, showing abstraction over shared AML layout patterns.
- Serial-bus converters illustrate ACPICA’s layered model: common serial-bus fields first, then subtype-specific flags and payload.

## `sources/bpf-next/drivers/acpi/acpica/rsutils.c`
Purpose: low-level utilities for bitmask conversion, safe field movement, resource-source handling, and method-level resource retrieval/set operations.

Important symbols/configuration:
- Bitmask helpers: `acpi_rs_decode_bitmask`, `acpi_rs_encode_bitmask`.
- Copy/length helpers: `acpi_rs_move_data`, `acpi_rs_set_resource_length`, `acpi_rs_set_resource_header`.
- Optional-string helpers: `acpi_rs_get_resource_source`, `acpi_rs_set_resource_source`.
- Method wrappers: `acpi_rs_get_{prt,crs,prs,aei}_method_data`, `acpi_rs_get_method_data`, `acpi_rs_set_srs_method_data`.

Dependencies:
- Calls into namespace/interpreter utilities such as `acpi_ut_evaluate_object`, `acpi_ns_evaluate`, reference management, and buffer/object allocation.
- Uses constructors in `rscreate.c`.

Integration role:
- Provides both data-plane helpers used by converters and control-plane helpers used by public resource APIs.

Risks:
- `acpi_rs_set_resource_source` bases presence on `string_length`, but also copies with `strcpy`; caller invariants around stored length and null-termination matter.
- `acpi_rs_move_data` treats 8-bit and string/blob cases as raw `memcpy`, while wider moves use endian/misalignment-safe macros.
- `_SRS` path allocates an AML buffer and wraps it in a temporary internal object; failure paths must preserve ownership, which is handled but subtle.

Study notes:
- `acpi_rs_get_resource_source` rounds copied string storage to native word size because internal resource entries must stay aligned.
- Method wrappers always evaluate firmware objects first, then translate their returned buffers/packages into ACPICA’s public resource structures.

## `sources/bpf-next/drivers/acpi/acpica/rsxface.c`
Purpose: exported public resource-manager interfaces for callers of ACPICA.

Important symbols/configuration:
- Validation helper: `acpi_rs_validate_parameters`.
- Exported getters/setters: `acpi_get_irq_routing_table`, `acpi_get_current_resources`, `acpi_get_possible_resources`, `acpi_set_current_resources`, `acpi_get_event_resources`.
- Helpers/utilities: `acpi_resource_to_address64`, `acpi_get_vendor_resource`, `acpi_walk_resource_buffer`, `acpi_walk_resources`.
- Internal matcher: `acpi_rs_match_vendor_resource`.

Dependencies:
- Uses method helpers from `rsutils.c`.
- Resource walking depends on internal list format built by `rscreate.c`.
- Device-handle validation uses namespace helpers.

Integration role:
- This is the API boundary between ACPICA internals and consumers needing resource templates or walking firmware resources.

Risks:
- Public walkers depend on valid internal list formatting; buffer corruption or malformed firmware that slips through lower layers would surface here.
- `acpi_resource_to_address64` only handles address16/32/64, not extended address64.
- Vendor-resource matching assumes vendor payload conforms to typed UUID layout when `resource->type == VENDOR`.

Study notes:
- `acpi_walk_resources` is the high-level convenience path: fetch `_CRS/_PRS/_AEI/_DMA`, then iterate each internal descriptor with a callback.
- `acpi_get_vendor_resource` is implemented as a walk over standard resources rather than a separate parser.

## `sources/bpf-next/drivers/acpi/acpica/tbdata.c`
Purpose: table-manager support for acquiring, validating, deduplicating, loading, unloading, and tracking ACPI tables in the global root table list.

Important symbols/configuration:
- Acquire/release lifecycle: `acpi_tb_init_table_descriptor`, `acpi_tb_acquire_table`, `acpi_tb_release_table`, `acpi_tb_acquire_temp_table`, `acpi_tb_release_temp_table`, `acpi_tb_validate_table`, `acpi_tb_invalidate_table`, `acpi_tb_validate_temp_table`.
- Verification/dedup: `acpi_tb_compare_tables`, `acpi_tb_check_duplication`, `acpi_tb_verify_temp_table`.
- Root-list management: `acpi_tb_resize_root_table_list`, `acpi_tb_get_next_table_descriptor`, `acpi_tb_terminate`.
- Namespace ownership/load state: `acpi_tb_delete_namespace_by_owner`, `acpi_tb_allocate_owner_id`, `acpi_tb_release_owner_id`, `acpi_tb_get_owner_id`, `acpi_tb_is_table_loaded`, `acpi_tb_set_table_loaded_flag`, `acpi_tb_load_table`, `acpi_tb_install_and_load_table`, `acpi_tb_unload_table`, `acpi_tb_notify_table`.

Dependencies:
- Uses global root table list state, OS memory map/unmap hooks, checksum validation, namespace loader/deleter, event/GPE updates, and ACPICA mutex/RW-lock services.

Integration role:
- Not part of the resource-conversion pipeline; this is adjacent ACPICA infrastructure for table lifecycle management, but it shares the same repository subset and public export surface.

Risks:
- Duplication checking compares full table contents and preserves unloaded duplicates in the root list; that trades simplicity for unbounded list growth.
- Temporary table validation behavior changes when `acpi_gbl_enable_table_validation` is disabled, using header-only mapping as a workaround.
- Several paths rely on correct table-origin flags to decide whether memory is mapped/unmapped or directly referenced.

Study notes:
- Table descriptors separate physical address/origin from mapped pointer state; validation transitions a descriptor into a usable state.
- Load/unload logic is tightly coordinated with namespace ownership IDs and table event notifications.
