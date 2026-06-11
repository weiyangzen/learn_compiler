## `sources/bpf-next/sound/pci/asihpi/hpi6000.c`
- Purpose: HPI backend for PCI2040 + TI C6711/C6713-based ASI6200-family adapters; owns adapter creation, DSP bootload, host/DSP mailbox protocol, stream data transfer, and optional control-cache refresh.
- Important symbols/configuration: `HPI_6000()` is the entry point; `struct dsp_obj` maps per-DSP HPI registers; `struct hpi_hw_obj` stores BAR mappings, DSP count, cached DSP mailbox addresses, and host-side control cache. `HPI_HIF_ADDR()` binds offsets in `struct hpi_hif_6000` to DSP RAM. Error space is `HPI6000_ERROR_*`. `MAX_DSPS` is 2, with routing via `get_dsp_index()`.
- Dependencies/integration: relies on `hpi_internal.h` message/response ABI, `hpicmn.c` adapter registry and control-cache helpers, `hpidspcd.c` firmware reader, and OS MMIO/DMA helpers from `hpios.h`. Uses firmware-provided DSP mailbox fields such as `message_buffer_address`, `response_buffer_address`, and `control_cache_*`.
- Risks/study notes: boot path is hardware-specific and timeout-heavy; many failures collapse to generic DSP communication/bootload errors with adapter-specific `specific_error`. `hpi_write_word()`/`hpi_read_word()` cannot surface fine-grained I/O failure. Global PCI assert counters are shared state. `hpi6000_send_data_check_adr()` is effectively disabled unless `CHECKING` is defined. Control cache coherence depends on polling `control_cache_is_dirty` and manual flushes.

## `sources/bpf-next/sound/pci/asihpi/hpi6000.h`
- Purpose: shared host/DSP mailbox contract for the 6000 backend.
- Important symbols/configuration: `struct hpi_hif_6000` defines the exact DSP-visible layout for `host_cmd`, `dsp_ack`, message/response buffer pointers, DSP identity, and control-cache metadata. Macros pack/extract `adapter_info`. Command values are `HPI_HIF_IDLE`, `HPI_HIF_GET_RESP`, `HPI_HIF_SEND_DATA`, `HPI_HIF_GET_DATA`, etc.
- Dependencies/integration: consumed directly by `hpi6000.c` via `offsetof()`-based address calculation, so field order is ABI-critical between host code and DSP firmware.
- Risks/study notes: no explicit packing attribute is used; correctness depends on natural `u32` layout. `HPI_NMIXER_CONTROLS` is only 200 here, much smaller than the 6205 path, so cache sizing differs by backend.

## `sources/bpf-next/sound/pci/asihpi/hpi6205.c`
- Purpose: HPI backend for C6205 bus-mastering adapters, handling DSP bootload, DMA mailbox protocol, host-buffered streaming, IRQ query, and control cache setup.
- Important symbols/configuration: `HPI_6205()` resolves adapter and delegates to `_HPI_6205()`. `struct hpi_hw_obj` stores BAR register pointers, DSP page state, the DMA `bus_master_interface`, per-stream locked buffers, and control cache DMA area. Bus-master protocol centers on `wait_dsp_ack()`, `send_dsp_command()`, `message_response_sequence()`, and `hpi6205_transfer_data()`.
- Dependencies/integration: depends on `hpi6205.h` for DMA ABI, `hpidspcd.c` for firmware images, `hpicmn.c` for adapter registry/cache helpers, and `hpios_locked_mem_*` for consistent DMA buffers. Streaming integrates with `struct hpi_hostbuffer_status` arrays shared with DSP via DMA.
- Risks/study notes: subsystem-message handling appears inconsistent in `HPI_6205()` because `HPI_OBJ_SUBSYSTEM` returns `HPI_ERROR_INVALID_OBJ_INDEX` instead of passing through to `_HPI_6205()`, while `subsys_create_adapter()` still exists. Host buffer ring arithmetic assumes power-of-two buffer sizes and monotonic `host_index`/`dsp_index`. Boot verification loop likely has a bug: on data mismatch it sets `err = 0` before breaking, which weakens verify failure reporting.

## `sources/bpf-next/sound/pci/asihpi/hpi6205.h`
- Purpose: defines the host/DSP DMA mailbox ABI for 6205-class adapters.
- Important symbols/configuration: HIF states (`H620_HIF_RESET`, `IDLE`, `GET_RESP`, `SEND_DATA`, `GET_DATA`), large cache limit `HPI_NMIXER_CONTROLS 2048`, and `HPI6205_SIZEOF_DATA` 16 KiB. `struct bus_master_interface` is the central shared-memory block containing command/ack fields, transfer buffer union, control-cache descriptor, async buffer descriptor, and per-stream status arrays.
- Dependencies/integration: directly mapped into locked DMA memory by `hpi6205.c`; DSP firmware must use identical layout and semantics.
- Risks/study notes: ABI stability is critical because host and DSP synchronize through raw struct fields and DMA barriers only. `message_buffer_6205`/`response_buffer_6205` embed fixed extra `data[256]`, which constrains message payload sizing.

## `sources/bpf-next/sound/pci/asihpi/hpi_internal.h`
- Purpose: core internal ABI for HPI messages/responses, adapter resources, control-cache record formats, DMA buffer descriptors, and backend entry-point declarations.
- Important symbols/configuration: defines object/function IDs, `struct hpi_message` and `struct hpi_response`, stream/control/mixer payload unions, `struct hpi_hostbuffer_status`, `struct hpi_pci`, and compact control-cache structs. `compile_time_assert` guards ABI sizes such as message buffers and DSP code headers.
- Dependencies/integration: included nearly everywhere; backends depend on exact field layout for transport, while cache code in `hpicmn.c` depends on the cache structs here. Also declares OS hooks from `hpios.h`.
- Risks/study notes: many structures are wire-format or DSP/shared-memory ABI, so packing/alignment changes are high risk. There is explicit 32-bit compatibility handling for stream data pointers. Function/object enums are dense and backend dispatch relies on them staying stable.

## `sources/bpf-next/sound/pci/asihpi/hpi_version.h`
- Purpose: single source of driver/HPI protocol version constants used for firmware compatibility checks.
- Important symbols/configuration: `HPI_VER` is `4.14.3`, `HPI_VER_STRING` is `"4.14.03"`, `HPI_LIB_VER` is `10.4.0`, and helper macros construct/extract version components.
- Dependencies/integration: `hpidspcd.c` compares firmware header version against `HPI_VER`, treating major mismatch as incompatible and minor/release mismatch as warning-only.
- Risks/study notes: changing `HPI_VER` affects firmware acceptance logic; comments indicate this is the only intended edit point for version bumps.

## `sources/bpf-next/sound/pci/asihpi/hpicmn.c`
- Purpose: shared runtime support for adapter registry, subsystem-level common messages, response validation, and host-side mixer control cache parsing/servicing.
- Important symbols/configuration: global `adapters` list with lock; `hpi_add_adapter()`, `hpi_delete_adapter()`, `hpi_find_adapter()`. Cache path uses `control_cache_alloc_check()`, `find_control()`, `hpi_check_control_cache[_single]()`, and `hpi_cmn_control_cache_sync_to_msg[_single]()`.
- Dependencies/integration: used by both 6000 and 6205 backends. Expects DSP-populated cache buffers to contain `struct hpi_control_cache_info`-prefixed variable-size records matching definitions in `hpi_internal.h`.
- Risks/study notes: cache initialization is lazy and trusts DSP-provided sizes/types; malformed cache content can disable caching or misindex controls. Adapter duplication is handled by relocating to a free slot, which changes externally visible index. Response validation only checks type/object/function, not size/content.

## `sources/bpf-next/sound/pci/asihpi/hpicmn.h`
- Purpose: shared declarations for adapter objects, cache objects, IRQ query callback type, and common helper APIs.
- Important symbols/configuration: `struct hpi_adapter_obj` is the per-adapter anchor used by all backends, holding PCI resources, type/index, DSP lock, crash count, cache flag, backend-private pointer, IRQ callback, and hostbuffer status pointers. `struct hpi_control_cache` wraps parsed cache metadata and lookup table.
- Dependencies/integration: backends populate `priv`, cache flags, IRQ callback, and hostbuffer pointers; `hpicmn.c` owns the functions declared here.
- Risks/study notes: this struct is copied into the global adapter array by value in `hpi_add_adapter()`, so callers must ensure embedded pointers remain valid after copy and must re-fetch with `hpi_find_adapter()` when needed.

## `sources/bpf-next/sound/pci/asihpi/hpidebug.c`
- Purpose: minimal debug-level state and printk-based dump helpers.
- Important symbols/configuration: global `hpi_debug_level`, setters/getters, `hpi_debug_message()` summary printer for messages, and `hpi_debug_data()` hex-dumps up to 8 lines of 8 words.
- Dependencies/integration: backing implementation for macros in `hpidebug.h`; uses kernel logging only.
- Risks/study notes: debug output is intentionally shallow; `sz_fileline` parameter is unused in `hpi_debug_message()`. Data dump length is capped, so large payload inspection is partial.

## `sources/bpf-next/sound/pci/asihpi/hpidebug.h`
- Purpose: compile-time debug/logging facade used throughout the HPI code.
- Important symbols/configuration: log levels from `ERROR` to `VERBOSE`, `HPI_DEBUG_LOG`, `HPI_DEBUG_ASSERT`, `HPI_DEBUG_MESSAGE`, `HPI_DEBUG_RESPONSE`, and optional `FILE_LINE` tagging via `SOURCEFILE_NAME`.
- Dependencies/integration: depends on OS-defined `HPI_DEBUG_FLAG_*` printk prefixes from `hpios.h`/kernel headers and on `hpi_debug_level` from `hpidebug.c`.
- Risks/study notes: macros inline logging decisions everywhere, so log semantics are compile-time/source-location sensitive. `compile_time_assert` fallback here can collide conceptually with the version in `hpi_internal.h` if included in unusual orders.

## `sources/bpf-next/sound/pci/asihpi/hpidspcd.c`
- Purpose: firmware-loader-backed DSP code reader for bootloading adapter DSPs.
- Important symbols/configuration: `hpi_dsp_code_open()` requests `asihpi/dsp%04x.bin`, validates `struct code_header` (`"CODE"` tag, adapter ID, size, major version), and initializes sequential word/block readers. `hpi_dsp_code_rewind()`, `hpi_dsp_code_read_word()`, and `hpi_dsp_code_read_block()` expose a linear parser over the firmware blob.
- Dependencies/integration: used by both `hpi6000.c` and `hpi6205.c` bootloaders; depends on `request_firmware()`/`release_firmware()`, PCI device context, and `hpi_version.h`.
- Risks/study notes: `os_error_code` is accepted but never filled in this visible code. Block readers cast firmware bytes directly to `u32 *`, so firmware endianness/layout must match host expectations. Only major version mismatch is fatal.

## `sources/bpf-next/sound/pci/asihpi/hpidspcd.h`
- Purpose: public declarations for the DSP firmware reader and firmware header ABI.
- Important symbols/configuration: `struct code_header` is fixed at 20 bytes and contains size, `"CODE"` type, adapter ID, firmware version, and checksum. `struct dsp_code` tracks header, total word length, read cursor, and private loader state.
- Dependencies/integration: included by bootloader backends; `compile_time_assert` enforces header size, which must also match the external DSP binary generator mentioned in comments.
- Risks/study notes: checksum exists in the header but no verification is visible here. Header layout is effectively an on-disk ABI; changes would break both firmware generation and runtime loading.
