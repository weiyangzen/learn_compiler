## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.hpp`
Purpose: declares the mapping layer that relates input Babeltrace Trace IR objects to cloned output objects for the `debug-info` filter.

Important symbols/configuration: `debug_info_trace_ir_mapping_status` currently exposes only `OK` and `MEMORY_ERROR`; `field_class_resolving_context` holds weak pointers to root field classes needed to resolve dynamic-array/variant selector paths; `trace_ir_metadata_maps` tracks trace-class-level clones (`stream_class_map`, `event_class_map`, `field_class_map`, `clock_class_map`); `trace_ir_data_maps` tracks runtime object clones (`stream_map`, `packet_map`); `trace_ir_maps` owns both top-level hash tables and the injected debug-info field name.

Dependencies: GLib `GHashTable`, Babeltrace2 object model/types, `BT_ASSERT`, and out-of-line constructors/destructors declared here and implemented elsewhere.

Integration role: central contract between metadata-copy code and runtime data-copy code; the inline `borrow_*` helpers lazily create per-trace/per-trace-class map bundles from input objects.

Risks: hash keys are weak upstream addresses, so lifetime management must stay aligned with destruction listeners; lazy creation happens inside lookup helpers, so callers must expect allocation during “borrow”; the inline helpers assume stream/packet/event ownership relations are intact.

Study notes: this header defines the ownership model of the whole debug-info filter; understanding `metadata_maps` vs `data_maps` is the key to reading the copy implementation.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.cpp`
Purpose: copies trace-class, stream-class, event-class, clock-class, and selected field-class metadata from input IR to output IR, injecting a `debug_info` structure when the common context is compatible.

Important symbols/configuration: `copy_trace_class_content()`, `copy_stream_class_content()`, `copy_event_class_content()` are the main entry points; `copy_clock_class_content()` handles MIP-conditional properties like UUID vs namespace/UID/origin metadata; `copy_event_common_context_field_class_content()` appends `debug_info_fc_name` with `bin`, `func`, and `src` string members when `is_event_common_ctx_dbg_info_compatible()` returns true.

Dependencies: relies on mapping helpers from `trace-ir-mapping.hpp`, field-class copy internals from `trace-ir-metadata-field-class-copy.hpp`, compatibility check from `utils.hpp`, and Babeltrace2 setters/getters/status enums. Logging macros are used heavily for error propagation.

Integration role: this is the semantic copy layer used when new mapped metadata objects are created; it preserves most original metadata while deliberately not copying some identifiers (`stream class UID`, `event class UID`) because the trace is being modified.

Risks: behavior branches on graph MIP version, so compatibility bugs can surface if MIP 0/1 differences are mishandled; common-context mutation is special-cased here instead of abstracted, which is called out by the in-code TODO; on append/set failures, partially constructed output objects depend on external cleanup.

Study notes: the code treats user attributes as safely reusable frozen values; pay attention to where field-class resolving context is populated before copying nested field classes, because dynamic references depend on that setup.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.hpp`
Purpose: public declarations for metadata-copy routines used within the debug-info plugin.

Important symbols/configuration: exposes copy APIs for trace, stream, event, and field classes plus `create_field_class_copy()` and the special `copy_event_common_context_field_class_content()` hook.

Dependencies: Babeltrace2 headers and `trace-ir-mapping.hpp`.

Integration role: thin interface boundary between higher-level mapping/orchestration code and the concrete metadata-copy implementation.

Risks: no extra abstraction or ownership notes here beyond parameter naming, so correct usage depends on understanding the implementation and the mapping structs.

Study notes: use this header as the index of supported copy operations; it shows which routines are intended to be called from outside the field-class-copy implementation unit.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.cpp`
Purpose: implements deep cloning of Babeltrace field classes, including structures, arrays, options, variants, enumerations, blobs, and MIP-specific selector/length references.

Important symbols/configuration: `walk_field_path()` and `resolve_field_path_to_field_class()` resolve MIP 0 selector/length paths against `field_class_resolving_context`; `create_field_class_copy_internal()` creates skeletal output field classes and immediately inserts them into `field_class_map`; `copy_field_class_content_internal()` fills in type-specific properties; helper families handle each field-class type, with MIP-split creation for options/dynamic arrays/variants.

Dependencies: Babeltrace2 field-class APIs, GLib hash table lookups for previously cloned selector/length field classes, metadata-copy wrapper header, and `bt_common_abort()` for impossible states.

Integration role: foundational copier used by stream/event metadata copy code; its early insertion into `field_class_map` enables later resolution of self-referential structures such as variants and dynamic arrays.

Risks: correctness depends on copying order and on `field_class_map` being populated before selector/length resolution; unsupported or unexpected field types abort the process; several paths assert the selector/length target was already cloned, so broken resolving context setup becomes a hard failure; reference cleanup is manual and unevenly distributed across branches.

Study notes: this file is where Babeltrace MIP 0 field paths transition to MIP 1+ field locations; studying the `create_*_mip_0` vs `*_mip_1_plus` helpers clarifies compatibility handling.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.hpp`
Purpose: internal declarations for low-level field-class copy creation/fill routines.

Important symbols/configuration: `create_field_class_copy_internal()` builds bare cloned field classes; `copy_field_class_content_internal()` populates their properties and nested members/options.

Dependencies: Babeltrace2 and `trace-ir-mapping.hpp`.

Integration role: private bridge used by higher-level metadata-copy code; separates skeletal object creation from content copying.

Risks: because the API is intentionally low-level, callers must preserve ordering and map invariants themselves.

Study notes: this header marks the field-class-copy layer as an implementation detail; the public wrappers live in `trace-ir-metadata-copy.hpp`.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.cpp`
Purpose: small debug-info helper utilities for path handling and event-common-context eligibility checks.

Important symbols/configuration: `get_filename_from_path()` returns the last path element without allocating; `is_event_common_ctx_dbg_info_compatible()` requires absence of the debug-info member plus `ip` as unsigned integer and `vpid` as signed 32-bit integer.

Dependencies: Babeltrace2 field-class inspection APIs and constants from `debug-info.hpp` such as `IP_FIELD_NAME` and `VPID_FIELD_NAME`.

Integration role: used by metadata-copy code to decide whether it can safely inject the debug-info structure into common context.

Risks: `get_filename_from_path()` returns the original string on trailing slash or “error”, which is simple but ambiguous; compatibility logic is strict and schema-dependent, so traces with semantically equivalent but differently typed fields will be skipped.

Study notes: this file captures the plugin’s minimum schema contract for debug-info enrichment.

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.hpp`
Purpose: declares the two utility helpers used inside the debug-info plugin.

Important symbols/configuration: `get_filename_from_path()`, `is_event_common_ctx_dbg_info_compatible()`.

Dependencies: `stdbool.h` and Babeltrace2 types.

Integration role: small shared interface for utility logic.

Risks: none beyond the implementation semantics in `utils.cpp`.

Study notes: this header is mainly useful for locating the compatibility predicate used during metadata mutation.

## `sources/babeltrace/src/plugins/lttng-utils/plugin.cpp`
Purpose: registers the `lttng-utils` plugin and its `debug-info` filter component with Babeltrace.

Important symbols/configuration: `BT_PLUGIN_WITH_ID(lttng_utils, "lttng-utils")`; filter class ID/name `debug_info` / `"debug-info"`; hooks include init/finalize, supported-MIP negotiation, iterator init/finalize, seek-beginning support, and `debug_info_msg_iter_next`.

Dependencies: Babeltrace2 plugin registration macros and `debug-info/debug-info.hpp` for callback symbols.

Integration role: plugin entrypoint; without this file the debug-info component would not be discoverable by the Babeltrace plugin loader.

Risks: registration is macro-driven, so signature mismatches show up at build/link time rather than here; all behavior is delegated to symbols declared elsewhere.

Study notes: this file is the manifest of the exported filter surface, not the implementation.

## `sources/babeltrace/src/plugins/text/details/colors.h`
Purpose: tiny inline color adapter layer for the `details` sink.

Important symbols/configuration: one helper per foreground/background/style escape sequence; each returns `""` unless `ctx->details_comp->cfg.with_color` is true.

Dependencies: `bt_common_color_*()` helpers from `common/common.h` and the `details_write_ctx` definition from `write.h`.

Integration role: keeps rendering code branch-light by centralizing the color-on/off check.

Risks: none significant; every call relies on a live `details_write_ctx`.

Study notes: this header is intentionally repetitive; the pattern matters more than the individual functions.

## `sources/babeltrace/src/plugins/text/details/details.c`
Purpose: lifecycle, configuration, and consume loop for the `sink.text.details` component.

Important symbols/configuration: supported MIP range is `0..1`; params include `color`, `path`, `with-metadata`, `with-data`, `with-time`, `with-trace-name`, `with-stream-class-name`, `with-stream-class-namespace`, `with-stream-name`, `with-uuid`, `with-uid`, and `compact`; `create_details_comp()` allocates maps/buffers; `details_graph_is_configured()` creates the upstream iterator; `details_consume()` pulls messages, formats them with `details_write_message()`, writes/flushed output, and releases messages.

Dependencies: GLib hash tables/strings, Babeltrace2 sink and iterator APIs, parameter validation helpers, and the formatter in `write.c`.

Integration role: orchestrates the details sink as a configurable text renderer with optional metadata emission and output redirection.

Risks: output is flushed after each message, which simplifies incremental output but may hurt throughput; destruction-listener removal is defensive and clears current-thread errors if removal fails; file open/close and iterator setup are failure points; consume path assumes formatter fully owns string-buffer reset behavior.

Study notes: `details_comp` owns both formatting state and object-lifetime tracking tables; this file is the control plane, while `write.c` is the presentation engine.

## `sources/babeltrace/src/plugins/text/details/details.h`
Purpose: shared data structures and public function declarations for the details sink.

Important symbols/configuration: `details_trace_class_meta` records which stream/event classes were already printed for a trace class plus its destruction-listener ID; `details_trace` associates traces with component-local unique IDs; `details_comp` stores config flags, output stream, metadata and trace maps, message iterator, and output buffer.

Dependencies: GLib, Babeltrace2, stdio, and standard booleans.

Integration role: state contract shared by initialization, object-lifetime management, and writing code.

Risks: the weak-key ownership model requires listeners to keep `meta` and `traces` consistent; comments note assumptions about immutability of trace-class contents.

Study notes: reading this header first makes `obj-lifetime-mgmt.c` and `write.c` much easier to follow.

## `sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.c`
Purpose: manages weak-reference bookkeeping for metadata-print suppression and per-trace unique IDs in the details sink.

Important symbols/configuration: destruction listeners remove dead trace classes/traces from component hash tables; `borrow_trace_class_meta()` lazily creates per-trace-class metadata state and registers the listener; `details_need_to_write_*()` and `details_did_write_*()` implement “print metadata once” semantics; `details_trace_unique_id()` lazily assigns increasing IDs via `next_unique_trace_id`.

Dependencies: Babeltrace2 destruction-listener APIs, GLib hash tables, `details.h`, and `write.h`.

Integration role: supports `write.c` by deciding whether a trace class/stream class/event class should be rendered again and by providing stable follow-tag IDs for data messages.

Risks: listener-registration failure leaves metadata untracked; unique IDs are process/component-local and monotonically increasing, so they are useful for readability only; functions assert expected configuration (`with_meta`) in several places.

Study notes: this file explains why `write.c` can cheaply avoid reprinting metadata and still tag streams consistently across messages.

## `sources/babeltrace/src/plugins/text/details/obj-lifetime-mgmt.h`
Purpose: declares metadata-print tracking and trace-ID allocation helpers for the details sink.

Important symbols/configuration: `details_need_to_write_meta_object()`, `details_did_write_meta_object()`, `details_need_to_write_trace_class()`, `details_did_write_trace_class()`, `details_trace_unique_id()`.

Dependencies: GLib, Babeltrace2, booleans, and `write.h`.

Integration role: narrow interface between presentation code and lifetime/bookkeeping logic.

Risks: callers must respect the preconditions implied by `with_meta` and valid trace/trace-class pointers.

Study notes: use this header to map the metadata emission policy before diving into `try_write_meta()`.

## `sources/babeltrace/src/plugins/text/details/write.c`
Purpose: full text-rendering engine for the details sink, covering metadata objects, live message data, nested values/fields, colors, sorting, and formatting.

Important symbols/configuration: formatting helpers (`format_uint`, `format_int`, indentation writers, property writers); metadata renderers for field classes, clock classes, traces, stream classes, and event classes; `try_write_meta()` emits trace/stream/event class definitions once per component lifetime; message writers handle event, stream begin/end, packet begin/end, discarded items, and iterator inactivity; `details_write_message()` dispatches by `bt_message_get_type()` and prepends separating blank lines when appropriate.

Dependencies: heavy use of Babeltrace2 reflection APIs across values, fields, field classes, traces, streams, packets, clocks, and messages; GLib arrays/ptr arrays/strings; lifetime helpers; color helpers; common formatting utilities.

Integration role: core user-visible behavior of `sink.text.details`; it translates trace IR plus message data into a readable, optionally colorized textual form with MIP-aware handling of field paths vs field locations.

Risks: many unsupported enum/type cases call `bt_common_abort()`, so malformed or newly added IR kinds will hard-fail; repeated sorting/allocation of temporary arrays improves deterministic output but adds overhead; `sprintf` is used into fixed buffers with format-controlled content; metadata and data formatting paths are intertwined, so config changes like `compact` affect multiple behaviors.

Study notes: this file is best read in layers: primitive writers, field/value printers, metadata writers, then per-message writers. The MIP 0 vs 1 branching around field paths/locations mirrors the copy code in the debug-info plugin.

## `sources/babeltrace/src/plugins/text/details/write.h`
Purpose: declares the write context and top-level message formatting function for the details sink.

Important symbols/configuration: `details_write_ctx` carries weak access to `details_comp`, its output `GString`, and current indentation; `details_write_message()` writes one message into the component buffer.

Dependencies: GLib, Babeltrace2, booleans, and `details.h`.

Integration role: shared contract between `details.c`, `colors.h`, `obj-lifetime-mgmt.*`, and `write.c`.

Risks: the context borrows component-owned state, so it must not outlive a single formatting call.

Study notes: minimal but central; almost every details submodule depends on this context type.

## `sources/babeltrace/src/plugins/text/dmesg/dmesg.c`
Purpose: implements a source component that parses Linux `dmesg` text lines into Babeltrace messages.

Important symbols/configuration: supported MIP range is `0..1`; params are `no-extract-timestamp` and `path`; `dmesg_component` owns lazily created trace metadata and one stream/event class; `create_event_payload_fc()` builds a payload struct with a single `str` string member; `create_init_event_msg_from_line()` parses either `[sec.usec]` or `[YYYY-MM-DD HH:MM:sec.msec]` prefixes and lazily creates metadata once timestamp presence is known; iterator state machine emits stream beginning, event(s), then stream end.

Dependencies: Babeltrace2 source/message APIs, GLib strings, `bt_getline`, UTC conversion helper `bt_timegm`, parameter validation, libc I/O/string/ctype.

Integration role: converts plain text kernel log streams into a simple trace with one stream and one `"string"` event class, making them consumable by downstream Babeltrace sinks like `pretty` or `details`.

Risks: `dmesg_msg_iter_seek_beginning()` resets state variables but does not visibly `fseek()`/rewind the file handle here, so actual reseek behavior depends on framework behavior outside this snippet; empty/whitespace-only lines are skipped, which may drop significant blank separators; timestamp detection is heuristic and format-limited; `last_clock_value` is updated but unused in this file.

Study notes: the lazy metadata creation tied to first parsed line is the main design choice. It lets the component decide whether a clock class is needed without pre-scanning input.

## `sources/babeltrace/src/plugins/text/dmesg/dmesg.h`
Purpose: public declarations for the `text.dmesg` source component and its iterator hooks.

Important symbols/configuration: init/finalize, supported-MIP negotiation, iterator init/finalize/next, and seek-beginning capability/method.

Dependencies: booleans and Babeltrace2.

Integration role: interface consumed by plugin registration macros in `text/plugin.c`.

Risks: none in the header; behavior details are all in `dmesg.c`.

Study notes: use it as the exported surface summary for the dmesg source.

## `sources/babeltrace/src/plugins/text/plugin.c`
Purpose: registers the `text` plugin and its three component classes: `pretty` sink, `dmesg` source, and `details` sink.

Important symbols/configuration: plugin metadata (`description`, `author`, `license`, `version`); each component class declares description/help text plus init/finalize and MIP/iterator hooks as needed.

Dependencies: Babeltrace2 plugin macros and component headers from `pretty`, `dmesg`, and `details`.

Integration role: plugin manifest for plain-text input/output functionality.

Risks: macro registration hides control flow; runtime availability depends on linked implementations matching these declared hooks.

Study notes: this file is the quickest way to see the public plugin topology.

## `sources/babeltrace/src/plugins/text/pretty/pretty.c`
Purpose: setup, parameter parsing, iterator hookup, and consume loop for the classic pretty-print sink.

Important symbols/configuration: supported MIP range is `0..1`; `pretty_component` lifecycle is handled by `create_pretty()`/`destroy_pretty_data()`; `handle_message()` only renders `EVENT`, `DISCARDED_EVENTS`, and `DISCARDED_PACKETS`; params include color, output path, timestamp controls, verbosity, field/name visibility switches, and enum-flag printing; `apply_params()` expands defaults like `name-default` and `field-default` into many specific booleans; `set_use_colors()` derives final color behavior from chosen mode and output destination.

Dependencies: Babeltrace2 sink/iterator APIs, GLib strings/ptr arrays, param-validation helpers, common utilities, and printing routines declared in `pretty.h` but implemented elsewhere.

Integration role: control plane for the `sink.text.pretty` component, which emits Babeltrace 1-style compact textual output.

Risks: output-file open error logging appears to reference `validate_error` instead of the path, which is likely misleading in failures; only a subset of message types is handled, so others are silently ignored by `handle_message()`; enum-label arrays are preallocated only when `print-enum-flags` is enabled, so downstream code must respect that option.

Study notes: this file is mostly about option normalization. The actual formatting logic is delegated to `pretty_print_*` helpers not shown here.

## `sources/babeltrace/src/plugins/text/pretty/pretty.h`
Purpose: declares the pretty sink’s state, option model, and externally implemented printing hooks.

Important symbols/configuration: `ENUMERATION_MAX_BITFLAGS_COUNT` fixes reusable label-array capacity to 64 bits; `pretty_default` and `pretty_color_option` encode option policy; `pretty_options` expands all CLI-visible toggles; `pretty_component` stores iterator, output streams, formatting buffers, timestamp deltas, reusable enumeration-label arrays, and component identity/logging fields.

Dependencies: GLib, stdio, booleans, and Babeltrace2.

Integration role: shared structure definition for pretty component initialization and rendering code.

Risks: many booleans create a large configuration surface with interacting defaults; reusable `enum_bit_labels` improve performance but require careful reset discipline in the unseen printing code.

Study notes: this header explains the option explosion in `pretty.c`; the sink is heavily parameter-driven compared to `details`.
