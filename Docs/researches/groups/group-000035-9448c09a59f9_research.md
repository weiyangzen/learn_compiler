## `sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.cpp`
- Purpose: implements the LTTng live relay control-plane client for the `ctf.lttng-live` source, covering URL parsing, TCP connect/handshake, session discovery, attach/detach, metadata fetch, index fetch, packet fetch, and new-stream polling.
- Important symbols/config: `lttng_live_recv()`/`lttng_live_send()` do full-buffer socket I/O with interruption-aware cancellation; `LTTNG_LIVE_MAJOR`/`LTTNG_LIVE_MINOR_15` negotiate protocol version; `LttngViewerSession` abstracts ABI differences between viewer protocol v2.4 and v2.15, including variable-length hostname/session names and trace format.
- Dependencies/integration: depends on `lttng-viewer-abi.hpp` wire structs, `data-stream.hpp`/`metadata.hpp` constructors, and `lttng-live.hpp` iterator/session state; returns Babeltrace C++ values in `live_viewer_connection_list_sessions()` and drives iterator/session state transitions (`attached`, `new_streams_needed`, metadata-needed flags, stream quiescent/EOF states).
- Risks/study notes: heavy reliance on exact ABI layout and endian conversion; `gethostbyname()` and `sockaddr_in` make this IPv4-only and non-reentrant; receive buffers for v2.15 session names/hostnames are overprovisioned with a fixed `+1024` margin rather than validated against protocol lengths; socket operations have no timeout path, so correctness depends on relay behavior and external cancellation.

## `sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.hpp`
- Purpose: declares the live viewer connection object and the public control/data APIs used by the LTTng live source.
- Important symbols/config: `live_viewer_connection` stores parsed URL pieces, socket, negotiated protocol version, `in_query` mode, and a weak `lttng_live_msg_iter *`; status enums normalize relay outcomes (`OK`, `ERROR`, `INTERRUPTED`) plus metadata/stream-byte result enums mapped onto Babeltrace function statuses.
- Dependencies/integration: uses `BT_SOCKET`, GLib-managed strings (`bt2c::GStringUP`), Babeltrace C++ value wrappers, and the iterator/session code declared elsewhere.
- Risks/study notes: this header exposes raw state rather than a narrow interface, so callers can couple to protocol/version internals; `packet_index` is the local decoded index format used after converting wire `lttng_viewer_index` replies.

## `sources/babeltrace/src/plugins/ctf/plugin.cpp`
- Purpose: registers the `ctf` Babeltrace plugin and its component classes.
- Important symbols/config: exports plugin metadata (`BT_PLUGIN`, description, author, license, version `2.1.0`) and registers three components: `ctf.fs` source, `ctf.fs` sink, and `ctf.lttng-live` source.
- Dependencies/integration: binds plugin entry points to implementation functions from `fs-sink/fs-sink.hpp`, `fs-src/fs.hpp`, and `lttng-live/lttng-live.hpp`; `#ifndef BT_BUILT_IN_PLUGINS` controls whether a module entry symbol is emitted.
- Risks/study notes: this file is thin but ABI-significant because the macro-declared component names/IDs are the externally visible plugin contract.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.cpp`
- Purpose: resolves executable/shared-object debug information from ELF/DWARF, build IDs, and GNU debug links, then answers function-name, source-location, and binary-offset queries for instruction pointers.
- Important symbols/config: `bin_info_set_elf_file()` lazily opens ELF via the FD cache; `bin_info_set_dwarf_info*()` tries in-file DWARF, then `.build-id`, then `.gnu_debuglink`; `bin_info_lookup_function_name()` prefers DWARF and falls back to ELF symbols; PIC handling normalizes queried addresses relative to `low_addr`.
- Dependencies/integration: built on libelf/libdw plus local wrappers in `dwarf.hpp`, CRC checking from `crc32.h`, and cached file descriptors from `fd-cache`; consumed by the debug-info filter to populate enriched event fields.
- Risks/study notes: many lookups are linear scans over ELF sections, symbol tables, CUs, and DIEs, so runtime depends on higher-level IP caching; `bin_info_set_dwarf_info_from_path()` calls both `dwarf_end(dwarf_info)` and `g_free(dwarf_info)` on error, which looks allocator-incorrect; build-ID mismatch hard-fails later lookups, preventing fallback to whatever is present on disk.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.hpp`
- Purpose: declares the `bin_info` data model and lookup APIs for executable/debug metadata.
- Important symbols/config: `bin_info` holds address range, ELF/DWARF handles, optional build-ID/debuglink data, FD-cache handles, configuration (`debug_info_dir`, `is_pic`), and state flags (`file_build_id_matches`, `is_elf_only`); default lookup directories are `/usr/lib/debug`, `.debug`, and `.build-id`.
- Dependencies/integration: public API centers on `bin_info_create()`, `bin_info_set_build_id()`, `bin_info_set_debug_link()`, `bin_info_lookup_function_name()`, `bin_info_lookup_source_location()`, and `bin_info_get_bin_loc()`.
- Risks/study notes: `bin_info_has_address()` is an inline range check used widely by upper layers; the structure is mutable and stateful, with lazy ELF/DWARF opening and side-effecting flags that change later lookup behavior.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/crc32.c`
- Purpose: provides a simple file-descriptor CRC-32 implementation for GNU debuglink checksum validation.
- Important symbols/config: table-driven AUTODIN II polynomial implementation via `crctab[256]`, `CRC()` macro, and `crc32(int fd, uint32_t *crc)`.
- Dependencies/integration: used by `bin-info.cpp` to validate candidate separate debug files before opening them as DWARF sources.
- Risks/study notes: operates from the descriptor’s current file offset and does not rewind, so correctness depends on caller or FD-cache semantics; no partial-retry/error-detail handling beyond `-1`.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/crc32.h`
- Purpose: C-compatible declaration for the CRC helper.
- Important symbols/config: exports `crc32(int fd, uint32_t *crc)` under `extern "C"` for C++ callers.
- Dependencies/integration: included by the debug-info ELF/DWARF resolver.
- Risks/study notes: API is intentionally minimal; callers must manage descriptor position and lifetime.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.cpp`
- Purpose: implements the `lttng-utils.debug-info` filter component that mirrors incoming Trace IR messages while enriching event common context with resolved `bin`/`func`/`src` strings.
- Important symbols/config: `debug_info_component` stores parameters (`debug-info-field-name`, `debug-info-dir`, `target-prefix`, `full-path`); `debug_info_msg_iter` owns upstream iterator, IR maps, per-trace debug state, and FD cache; `debug_info` tracks per-trace/per-vpid binary maps and statedump quarks.
- Dependencies/integration: relies on `bin-info`, `trace-ir-data-copy`, `trace-ir-mapping`, FD caching, and param validation; hooks into Babeltrace filter init/finalize/iterator lifecycle and copies every upstream message into a mapped output trace graph.
- Risks/study notes: `update_event_statedump_if_needed()` only dispatches events whose name starts with `lttng_ust_statedump`, yet `handle_event_statedump()` also contains `lttng_ust_dl:*` and `lttng_ust_lib:*` handlers, so those load/unload paths appear unreachable from the visible code; `handle_event_lib_unload()` asserts removal success, which can abort on unmatched unloads; the IP-to-debug-info cache is not pruned on unload/remap, and the file itself contains a FIXME about bounded cache/invalidations; discarded-events/packets handlers appear to set counts when `get_count()` reports `NOT_AVAILABLE`, which is likely reversed logic.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.hpp`
- Purpose: declares the debug-info filter component/iterator entry points and the field-name constants expected in LTTng UST events.
- Important symbols/config: constant field names include `vpid`, `ip`, `baddr`, `crc`, `build_id`, `filename`, `is_pic`, `memsz`, and `path`; exports component init/finalize, supported-MIP query, iterator init/next/seek/finalize.
- Dependencies/integration: consumed by plugin registration and the rest of the debug-info implementation.
- Risks/study notes: the visible API assumes event schemas carry the exact field names above; schema compatibility is validated dynamically in the implementation, not enforced here.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.cpp`
- Purpose: wraps libdw with simpler compile-unit and DIE traversal helpers tailored to this plugin’s lookup patterns.
- Important symbols/config: `bt_dwarf_cu_*` manages CU iteration via `dwarf_nextcu`; `bt_dwarf_die_*` manages DIE creation/traversal, name/tag extraction, callsite file/line lookup for inlined subroutines, and address containment tests.
- Dependencies/integration: used exclusively by `bin-info.cpp` to implement DWARF-backed function/source resolution.
- Risks/study notes: traversal is cursor-mutation based, so `bt_dwarf_die_child()`/`bt_dwarf_die_next()` replace the wrapped `Dwarf_Die` in place; callers must recreate cursors for independent traversals and cannot naturally walk back to parents.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.hpp`
- Purpose: declares the lightweight DWARF wrapper types and helper APIs.
- Important symbols/config: `bt_dwarf_cu` stores current/next CU offsets and header size; `bt_dwarf_die` stores the owning CU, current `Dwarf_Die *`, and traversal depth semantics.
- Dependencies/integration: this header abstracts libdw details away from `bin-info.cpp`.
- Risks/study notes: the documented `bt_dwarf_die_next()` behavior is intentionally non-generic: a newly created DIE starts at depth 0 and `next()` enters the first child level, matching the plugin’s assumption that interesting function DIEs live below the CU root.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.cpp`
- Purpose: deep-copies Trace IR runtime objects and field values from input messages to output messages created by the debug-info filter.
- Important symbols/config: `copy_trace_content()`, `copy_stream_content()`, `copy_packet_content()`, and `copy_event_content()` clone object-level properties; `copy_field_content()` recursively handles scalar, struct, array, option, variant, and blob field classes, with MIP-1-specific trace namespace copying.
- Dependencies/integration: called from `trace-ir-mapping.cpp` and `debug-info.cpp` after compatible output metadata has been created.
- Risks/study notes: correctness depends on metadata-copy code producing field classes compatible enough for the many `BT_ASSERT_DBG` checks here; structure copying is by member name rather than index, which is important because the debug-info filter injects a new common-context member.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.hpp`
- Purpose: declares the Trace IR data-copy helpers and shares the common mapping status type from `trace-ir-mapping.hpp`.
- Important symbols/config: exported functions cover trace, stream, packet, event, and generic field copying.
- Dependencies/integration: used by mapping code and event-message handling in the filter.
- Risks/study notes: this is a narrow helper interface; most policy lives in the `.cpp` implementation.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.cpp`
- Purpose: builds and maintains the metadata/data mapping layer between input Trace IR objects and the duplicated output Trace IR graph used by the debug-info filter.
- Important symbols/config: separate mapping domains exist for metadata (`trace_ir_metadata_maps`: trace class, stream class, event class, field class, clock class) and runtime data (`trace_ir_data_maps`: trace, stream, packet); creation helpers progressively materialize mapped trace classes, traces, streams, event classes, and packets on demand.
- Dependencies/integration: uses GLib hash tables, Babeltrace destruction listeners, `trace-ir-data-copy`, and metadata-copy helpers to keep output objects synchronized with input lifetimes.
- Risks/study notes: several creators insert newly allocated mapped objects into hash tables before the subsequent copy step succeeds; on copy failure they return `nullptr` without removing the inserted object, so partially initialized mappings can remain cached; listeners remove per-trace/per-trace-class map entries automatically, which is central to avoiding stale object references during iterator reuse.
