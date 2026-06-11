## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-ctf-meta.hpp`
- Purpose: defines the sink’s internal “CTF IR” object model used between Babeltrace trace IR translation and final serialization/metadata emission. It models field classes, event classes, stream classes, and traces, plus constructors/destructors and typed downcasts.
- Important symbols: `fs_sink_ctf_field_class_type`; base/derived field-class structs (`*_int`, `*_struct`, `*_sequence`, `*_option`, `*_variant`); ownership helpers like `fs_sink_ctf_field_class_*_create*()` and `fs_sink_ctf_field_class_destroy()`; container helpers for struct members and variant options; `fs_sink_ctf_event_class`, `fs_sink_ctf_stream_class`, `fs_sink_ctf_trace`.
- Dependencies: GLib containers/strings (`GArray`, `GPtrArray`, `GHashTable`, `GString`), Babeltrace field/stream/trace APIs, UUID generation, and `BT_ASSERT*`/`bt_common_abort()` for defensive checks.
- Integration role: this header is the shared schema for `translate-trace-ir-to-ctf-ir.cpp`, `fs-sink-stream.cpp`, and both metadata emitters (`translate-ctf-ir-to-tsdl.cpp`, `translate-ctf-ir-to-json.cpp`).
- Risks: `fs_sink_ctf_field_class_destroy()` has no explicit `STATIC_BLOB` or `DYN_BLOB` cases even though those types are constructed elsewhere; destroying those objects would currently fall into `bt_common_abort()`. Also, many members are documented as weak pointers into trace IR, so lifetime assumptions depend on higher-level destruction ordering.
- Study notes: alignment is computed and propagated in this layer, so later writers rely on these precomputed `alignment`, `tag_is_before`, and `length_is_before` decisions rather than re-deriving layout from trace IR.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.cpp`
- Purpose: owns per-stream file output, serializes packets/events/fields into CTF binary data, and optionally writes LTTng packet index entries.
- Important symbols: `fs_sink_stream_create/destroy`, `fs_sink_stream_open_packet`, `fs_sink_stream_write_event`, `fs_sink_stream_close_packet`; recursive `write_field()` dispatch and type-specific writers (`write_bool_field`, `write_sequence_field`, `write_variant_field`, etc.); index helpers `write_index_header()` and `write_index_packet_entry()`.
- Dependencies: `bt_ctfser` for bit/byte-level packet writing, Babeltrace field accessors, GLib strings/tables, `lttng-index.hpp` for on-disk index structs/constants, and `try_translate_stream_class_trace_ir_to_ctf_ir()` for schema lookup.
- Integration role: this is the runtime data path behind `fs-sink.cpp` message handlers. It consumes the translated `fs_sink_ctf_*` metadata model and emits actual stream files plus `.idx` companions.
- Risks: serialization assumes writer-side layout matches translated metadata exactly, especially for generated option/variant selectors and dynamic lengths. `write_event_header()` hardcodes 64-bit event IDs/timestamps. `write_packet_context()` rewrites reserved packet context members in place, so any mismatch with metadata generation would corrupt trace readability.
- Study notes: streams without packets are wrapped in artificial packets capped around 4 MiB. Static/dynamic blobs bypass element recursion and write raw bytes directly, unlike arrays/sequences.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.hpp`
- Purpose: declares the per-output-stream state object used while consuming Babeltrace messages and writing CTF packets.
- Important symbols: `struct fs_sink_stream`; nested `packet_state`, `prev_packet_state`, `discarded_events_state`, `discarded_packets_state`; `next_packet_offset_bytes`; API declarations for create/destroy/open/write/close.
- Dependencies: `bt_ctfser`, GLib strings, stdio `FILE`, Babeltrace stream/packet/event types, and `bt2c::Logger`.
- Integration role: shared contract between `fs-sink.cpp` message handlers and `fs-sink-stream.cpp` serialization logic.
- Risks: many correctness checks rely on sentinel values like `UINT64_C(-1)` being initialized and preserved consistently. The struct stores weak `ir_stream` and translated `sc` pointers, so destruction order with trace/stream hash tables matters.
- Study notes: the discarded-events/packets sub-states exist solely for CTF 1.8 compatibility validation, not binary writing; the actual packet stream state is mostly in `packet_state`.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.cpp`
- Purpose: manages per-trace output directories, LTTng-style path derivation, metadata file emission, and destruction listener wiring.
- Important symbols: `fs_sink_will_create_lttng_index()`, `sanitize_trace_path()`, `make_lttng_trace_path_rel()`, `make_trace_path()`, `fs_sink_trace_create()`, `fs_sink_trace_destroy()`, and the `ir_trace_destruction_listener()`.
- Dependencies: GLib filesystem helpers (`g_mkdir*`, `g_file_test`), Babeltrace trace/environment APIs, the CTF IR translators, and metadata emitters for TSDL/JSON.
- Integration role: bridges component-level configuration (`fs_sink_comp`) with per-trace materialization. It creates output directories early and writes `metadata` only on trace destruction/final teardown.
- Risks: path derivation is strict about LTTng environment keys and version checks; any mismatch silently falls back to simpler naming. Metadata is written during destruction and aborts fatally on open/write failures, so cleanup is not best-effort here.
- Study notes: `assume_single_trace` bypasses all relative-path logic and uses the configured output directory directly. LTTng index creation is decoupled from CTF version and driven by explicit mode or tracer-name heuristics.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.hpp`
- Purpose: declares the per-trace state object that owns translated CTF IR, output paths, and live stream table.
- Important symbols: `struct fs_sink_trace` with `trace`, weak `ir_trace`, `ir_trace_destruction_listener_id`, `path`, `lttng_index_path`, `metadata_path`, and `streams`; APIs `fs_sink_trace_create/destroy` and `fs_sink_will_create_lttng_index`.
- Dependencies: GLib `GHashTable`/`GString`, Babeltrace trace APIs, and `bt2c::Logger`.
- Integration role: central object stored in `fs_sink_comp::traces`, referenced by stream creation and metadata generation.
- Risks: comments make clear that `ir_trace` is intentionally weak and lifetime is enforced through a destruction listener; misuse outside that pattern would leave dangling IR pointers.
- Study notes: the hash table owns `fs_sink_stream` instances, so removing a stream from the table is the close/free path.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.cpp`
- Purpose: implements the Babeltrace sink component lifecycle, parameter parsing/validation, MIP support reporting, upstream message consumption, and message-type-specific handling.
- Important symbols: parameter names and validator table `fs_sink_params_descr`; `configure_component()`; `ctf_fs_sink_init/consume/finalize/graph_is_configured/supported_mip_versions`; message handlers for event, packet, stream, and discarded-* messages; `borrow_stream()`.
- Dependencies: Babeltrace component and message iterator APIs, GLib filesystem/hash tables, parameter-validation helpers, `bt2`/`bt2c` wrappers/logging, and all trace/stream translation and writer modules.
- Integration role: this is the plugin entry point and orchestrator. It lazily creates `fs_sink_trace` and `fs_sink_stream` objects as messages arrive and routes runtime state transitions into the lower layers.
- Risks: compatibility policy is intentionally strict for discarded events/packets versus packet clock snapshots and ordering. In error cases it warns that generated traces may be incomplete. Artificial packets for packetless streams are a policy choice, not trace-IR-native behavior.
- Study notes: CTF version and MIP version are tightly coupled here: CTF 1.x requires MIP 0, CTF 2.x requires MIP 1. `create-lttng-index` accepts `auto|always|never`.

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.hpp`
- Purpose: defines component-wide configuration/state and declares exported sink callbacks.
- Important symbols: `enum fs_sink_lttng_index_mode`; `struct fs_sink_comp` fields for `output_dir_path`, `assume_single_trace`, ignored discarded-message flags, `create_lttng_index`, `quiet`, `ctf_version`, `traces`, and `upstream_iter`; callback declarations.
- Dependencies: Babeltrace sink component types, GLib, and `bt2c::Logger`.
- Integration role: shared state container passed through initialization, consume, graph-configured, and teardown paths; also consulted by translators and per-trace logic.
- Risks: `ctf_version` is a simple integer flag propagated widely, so unsupported combinations are guarded centrally in `fs-sink.cpp`.
- Study notes: comments document the key behavioral modes clearly; this header is the smallest high-level map of sink policy.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.cpp`
- Purpose: emits CTF 2 metadata stream fragments as JSON text from the internal `fs_sink_ctf_*` model plus source trace IR annotations.
- Important symbols: `jsonFromIrValue()`, `jsonClkClsFromIr()`, `jsonFcFromFs()`, `jsonStructFcMemberClassesFromFs()`, `jsonOptFcFromFs()`, `jsonVarFcFromFs()`, `jsonDataStreamClsFromFs()`, `jsonTraceClsFromFs()`, `appendFragment()`, `translate_trace_ctf_ir_to_json()`.
- Dependencies: `nlohmann::json`, Babeltrace C++ wrappers (`bt2::*`), JSON key constants from `../common/metadata/json-strings.hpp`, endian macros, UUID helpers, and the internal CTF IR model.
- Integration role: selected by `fs_sink_trace_destroy()` when `ctf_version == 2`; it serializes both translated layout decisions and preserved IR metadata such as identities, user attributes, environment, log level, and EMF URI.
- Risks: this code synthesizes hidden selector/length members for CTF-2 representations of “generated before” constructs, using UUID-derived names; consumers must honor those generated keys via field locations. It also assumes `mediaType()` is present for blobs and dereferences it directly.
- Study notes: the emitted metadata is record-separated with ASCII `0x1e`, not a single JSON document. Generated helper members are marked with `bt` namespaced attributes like `"is-key-only": true`.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.hpp`
- Purpose: declares the CTF-IR-to-JSON metadata translator entry point.
- Important symbols: `translate_trace_ctf_ir_to_json(struct fs_sink_ctf_trace *trace, GString *json)`.
- Dependencies: GLib `GString`; forward dependence on `fs_sink_ctf_trace`.
- Integration role: used only from trace finalization to build the metadata stream contents for CTF 2 output.
- Risks: the header does not include the `fs_sink_ctf_trace` definition, so callers depend on external include ordering or prior forward declarations.
- Study notes: minimal interface; the implementation does all heavy lifting.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.cpp`
- Purpose: renders the internal CTF IR into TSDL text for CTF 1.8 metadata.
- Important symbols: formatting helpers (`append_indent`, `append_uuid`, `append_integer_field_class_from_props`), recursive field emitters (`append_field_class`, `append_struct_field_class_members`, `append_option_field_class`, `append_variant_field_class`), class emitters (`append_event_class`, `append_stream_class`), and `translate_trace_ctf_ir_to_tsdl()`.
- Dependencies: GLib strings, Babeltrace C APIs for IR details, endian macros, and the internal CTF IR model.
- Integration role: selected by `fs_sink_trace_destroy()` when `ctf_version == 1`; it consumes translation decisions like generated length/tag refs and protected identifiers.
- Risks: it only supports the subset already normalized into the internal model; unsupported types are expected to have been translated away earlier. Option fields are downgraded into generated enum+variant constructs, so round-tripping is representational rather than exact.
- Study notes: many comments explain legacy-CTF compromises: booleans become 8-bit integers, bit arrays become hex integers, and generated selector/length fields are emitted immediately before dependent members when needed.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.hpp`
- Purpose: declares the CTF-IR-to-TSDL metadata translator entry point.
- Important symbols: `translate_trace_ctf_ir_to_tsdl(struct fs_sink_ctf_trace *trace, GString *tsdl)`.
- Dependencies: GLib `GString`; forward dependence on `fs_sink_ctf_trace`.
- Integration role: called during trace destruction for CTF 1.8 output.
- Risks: same interface caveat as the JSON header: relies on the including translation unit to already know or tolerate the incomplete `fs_sink_ctf_trace` type.
- Study notes: intentionally tiny surface area.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.cpp`
- Purpose: performs the core schema translation from Babeltrace trace IR field classes/paths into the sink’s simplified/internal CTF IR, including CTF 1.8 compatibility workarounds and reference-generation logic.
- Important symbols: `TraceIrToCtfIrCtx`; identifier helpers `ist_valid_identifier()` and `must_protect_identifier()`; field-path resolution helpers `create_relative_field_ref()`, `create_absolute_field_ref()`, `resolve_field_class()`; recursive translators `translate_*_field_class()`; ref-fixup pass `set_field_refs()`; object translators `translate_event_class()`, `translate_stream_class()`, `translate_trace_trace_ir_to_ctf_ir()`, and the `try_translate_*` lookup wrappers.
- Dependencies: GLib arrays/strings, Babeltrace field-class and field-path APIs, `bt2` wrappers for a few C++ conveniences, sink configuration (`ctf_version`, LTTng index mode), and the internal CTF IR constructors.
- Integration role: this is the normalization layer every writer depends on. It decides how unsupported IR concepts are represented in output metadata/data for both CTF 1.8 and CTF 2.
- Risks: it contains several format-sensitive fallbacks where failure changes emitted schema shape, especially around dynamic lengths, options, variants, and protected TSDL names. Visible bug: when setting `default_clock_class_name`, a prepended `_` for protected TSDL names is immediately overwritten by `g_string_assign(..., name)`, so name protection does not actually stick. Another important risk is that environment validation for `translate_trace_trace_ir_to_ctf_ir()` only allows signed integers and strings, which is stricter than the JSON emitter later supports.
- Study notes: the CTF 1.8 path-resolution logic strongly prefers short relative references because some readers do not support deep relative paths. The Trace Compass `cpu_id` packet-context workaround is explicitly encoded here and only activated when LTTng index creation is enabled.

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.hpp`
- Purpose: declares translation entry points from trace IR to the sink’s internal CTF IR for traces, stream classes, and event classes.
- Important symbols: `try_translate_event_class_trace_ir_to_ctf_ir()`, `try_translate_stream_class_trace_ir_to_ctf_ir()`, `translate_trace_trace_ir_to_ctf_ir()`.
- Dependencies: Babeltrace forward types plus external definitions of `fs_sink_comp`, `fs_sink_ctf_stream_class`, and `fs_sink_ctf_trace`.
- Integration role: this is the public internal API consumed by `fs-sink.cpp`, `fs-sink-stream.cpp`, and `fs-sink-trace.cpp`.
- Risks: similar to the other translator headers, it relies on incomplete types being known transitively; practical but loosely coupled.
- Study notes: the `try_translate_*` naming reflects cache-aware lookup semantics, not just pure translation.
