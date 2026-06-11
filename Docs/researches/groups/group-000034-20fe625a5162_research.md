## `sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.cpp`
- Purpose: implements file-backed CTF data stream access and index construction for `src.ctf.fs`. It maps packets from stream files, builds packet indexes from LTTng `.idx` files or by scanning packet headers, and exposes a `ctf::src::fs::Medium` used by the generic CTF reader.
- Important symbols: `getFileSize()`, `ctf_fs_ds_file_info`, `ds_file_mmap()/ds_file_munmap()`, `ctf_fs_ds_index::updateOffsetsInStream()`, `build_index_from_idx_file()`, `build_index_from_stream_file()`, `ctf_fs_ds_file_create()`, `ctf_fs_ds_file_build_index()`, `ctf::src::fs::Medium::buf()`.
- Dependencies/config: uses `bt2c::DataLen` heavily to keep byte/bit lengths explicit; relies on `bt_mmap` alignment helpers, GLib mapped files for `.idx`, `lttng-index.hpp` ABI structs, and `ctf::src::readPktProps()` to discover packet size, stream class, clock snapshots, and stream ID.
- Integration role: this is the bridge between raw stream files and the shared CTF decoding pipeline. `fs.cpp` builds `ctf_fs_ds_index` objects here, then message iterators consume the same files through `Medium::buf()`.
- Risks: `.idx` parsing assumes version-major `1`, rejects partial/misaligned files, and explicitly notes a 4 GB limit on 32-bit GLib mappings; `ctf_fs_ds_index_entry::path` is a weak C string pointer, so lifetime depends on owning `ctf_fs_ds_file_info`; `Medium::buf()` opens a fresh `ctf_fs_ds_file` for each call, so correctness depends on cheap reopen plus RAII cleanup.
- Study notes: the key invariant is that index entries define a logical stream offset (`offsetInStream`) separate from file offset (`offsetInFile`), allowing merged multi-file streams to be read as one contiguous medium.

## `sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.hpp`
- Purpose: declares the file-stream model used by the filesystem CTF source: file metadata, mmap state, packet index entries, grouped stream files, and the file-backed `Medium`.
- Important symbols: `ctf_fs_ds_file_info`, `ctf_fs_ds_file`, `ctf_fs_ds_index_entry`, `ctf_fs_ds_index`, `ctf_fs_ds_file_group`, `ctf_fs_ds_file_create()`, `ctf_fs_ds_file_build_index()`, `ctf::src::fs::Medium`.
- Dependencies/config: depends on `bt2c::DataLen`, `bt2c::Logger`, `ctf::src::Medium`, `ctf::src::TraceCls`/`DataStreamCls`, and `ctf_fs_file`.
- Integration role: `ctf_fs_ds_file_group` is the unit `fs.cpp` turns into one output port and one IR stream; `ctf_fs_ds_index_entry` carries the per-packet metadata later used for timestamp sorting, bug fixups, and stream-range queries.
- Risks: `ctf_fs_ds_index_entry::path` is documented as weak and owned elsewhere; `offsetInStream` starts equal to `offsetInFile` and must later be recomputed when groups are merged, so callers must invoke `updateOffsetsInStream()` at the right point.
- Study notes: the header shows the design split clearly: file ownership and mmap state stay in `ctf_fs_ds_file`, while stream-level ordering and packet metadata live in `ctf_fs_ds_index`.

## `sources/babeltrace/src/plugins/ctf/fs-src/file.cpp`
- Purpose: small helper to open a file, log the action, and cache its size.
- Important symbols: `ctf_fs_file_open()`.
- Dependencies/config: wraps `fopen`, `fstat`, `fileno`, and uses the `bt2c::FileUP` owner declared in the header.
- Integration role: used by stream discovery and by data-stream file creation before mmap-based reads happen.
- Risks: returns `-1` on failure without richer status typing; size is stored as `off_t`, so downstream code mixing it with `DataLen` must convert carefully.
- Study notes: this is intentionally narrow; file lifetime is managed by `ctf_fs_file::fp`, not by explicit close logic here.

## `sources/babeltrace/src/plugins/ctf/fs-src/file.hpp`
- Purpose: declares the minimal file wrapper used by the filesystem plugin.
- Important symbols: `ctf_fs_file` with `logger`, `path`, `fp`, and `size`; `ctf_fs_file_open()`.
- Dependencies/config: uses `bt2c::FileUP` for `FILE*` ownership and `bt2c::Logger` for per-file logging.
- Integration role: shared by directory scanning code in `fs.cpp` and mmap-backed stream access in `data-stream-file.cpp`.
- Risks: no copy/delete guards are declared, so accidental copies would be dangerous if they occurred elsewhere; this file does not show such use.
- Study notes: the struct is just a state holder; open/stat behavior lives entirely in `file.cpp`.

## `sources/babeltrace/src/plugins/ctf/fs-src/fs.cpp`
- Purpose: main implementation of the `src.ctf.fs` source component. It parses parameters, loads metadata, discovers stream files, groups/merges streams, applies tracer-specific index fixups, creates IR streams and output ports, and drives message iterator lifecycle/query entry points.
- Important symbols: iterator entry points `ctf_fs_iterator_init/next/seek_beginning/finalize`, component entry points `ctf_fs_init/finalize/query/get_supported_mip_versions`, trace construction `ctf_fs_component_create_ctf_fs_trace()`, grouping helpers `add_ds_file_to_ds_file_group()`, `create_ds_file_groups()`, merge helpers, and bug-fix pipeline `fix_packet_index_tracer_bugs()`.
- Dependencies/config: depends on metadata parsing (`parseMetadataStream`, `ctf_trace_class_configure_ir_trace`), packet property reads (`readPktProps`), file indexing from `data-stream-file.cpp`, parameter validation tables (`fs_params_entries_descr`), and Babeltrace IR/message iterator APIs.
- Integration role: this is the coordinator for the filesystem plugin. It assembles `ctf_fs_trace`, `ctf_fs_ds_file_group`, and `fs::Medium` into `ctf::src::MsgIter`, then exposes one output port per logical stream.
- Risks: stream grouping behavior changes based on presence of stream ID and beginning timestamp; duplicate elimination in merged indexes compares only packet size/timestamps/sequence number, not file path or offsets; several tracer bug workarounds decode packets again, which is correct but potentially expensive and sensitive to malformed data.
- Study notes: determinism is a recurring theme. Paths are sorted, data stream groups are later sorted by first file path, and port names are constructed from trace identity plus stream identifiers to keep output stable across runs.

## `sources/babeltrace/src/plugins/ctf/fs-src/fs.hpp`
- Purpose: declares the persistent state for the filesystem source component, its per-port and per-iterator data, and public helper APIs.
- Important symbols: `ctf_fs_trace`, `ctf_fs_port_data`, `ctf_fs_component`, `ctf_fs_msg_iter_data`, `ctf_fs_component_create_ctf_fs_trace()`, `read_src_fs_parameters()`, `ctf_fs_make_port_name()`, and all component/message iterator hook declarations.
- Dependencies/config: ties together trace metadata parse results (`MetadataStreamParser::ParseRet`), `ctf_fs_ds_file_group`, `ctf::src::MsgIter`, and clock-class configuration (`ClkClsCfg`).
- Integration role: defines the ownership graph for the plugin. `ctf_fs_component` owns the trace and port data; `ctf_fs_trace` owns stream groups; iterator data keeps weak pointers back into those structures.
- Risks: many fields are explicitly weak pointers, so lifetime depends on component teardown ordering; `ctf_fs_msg_iter_data` can stash a saved error/status pair between `next()` calls, which is subtle but required by the downstream batching contract.
- Study notes: `ctf_fs_trace::parseMetadata()` memoizes the parser result in `_mParseRet`; later methods assume metadata was parsed and assert accordingly.

## `sources/babeltrace/src/plugins/ctf/fs-src/metadata.hpp`
- Purpose: declares filesystem metadata helpers, but only the interface is visible here.
- Important symbols: `ctf_fs_metadata_set_trace_class()`, `ctf_fs_metadata_open_file()`, `ctf_metadata_is_packetized()`, plus `CTF_FS_METADATA_FILENAME`.
- Dependencies/config: depends on `ClkClsCfg`, `bt2::SelfComponent`, and a forward-declared `ctf_fs_trace`.
- Integration role: `fs.cpp` includes this header, but the actual code path shown there now uses `bt2c::dataFromFile()` and `parseMetadata()` directly for trace creation.
- Risks: the implementation is not in the prompt, so behavior around packetized metadata detection and file opening cannot be assessed from this subset.
- Study notes: this header suggests older or parallel metadata-loading paths still exist in the plugin even if the main visible construction path bypasses them.

## `sources/babeltrace/src/plugins/ctf/fs-src/query.cpp`
- Purpose: implements source-component queries for metadata text, trace stream info, and support detection.
- Important symbols: `metadata_info_query()`, `trace_infos_query()`, `support_info_query()`, plus helpers `add_range()`, `convertCyclesToNs()`, `populate_stream_info()`, `populate_trace_info()`.
- Dependencies/config: reuses `read_src_fs_parameters()` and `ctf_fs_component_create_ctf_fs_trace()` from `fs.cpp`; decodes metadata through `MetadataStreamDecoder`; validates query params with static descriptor tables.
- Integration role: exposes lightweight introspection without instantiating a running source component. `trace_infos_query()` still builds the same trace/index model, so query output reflects the same grouping/indexing logic as runtime execution.
- Risks: support detection returns heuristic weights (`0.0`, `0.75`) instead of a definitive boolean; `populate_stream_info()` assumes non-empty index entries and only sets ranges when both packet bounds exist.
- Study notes: `metadata_info_query()` normalizes CTF 1.8 plaintext output by prepending the `/* CTF 1.8 */` signature if the decoded metadata text lacks it.

## `sources/babeltrace/src/plugins/ctf/fs-src/query.hpp`
- Purpose: declares the three filesystem-source query handlers.
- Important symbols: `metadata_info_query()`, `trace_infos_query()`, `support_info_query()`.
- Dependencies/config: only depends on `bt2::Value` wrappers and a forward-declared `bt2c::Logger`.
- Integration role: used by `ctf_fs_query()` dispatch in `fs.cpp`.
- Risks: none visible here; this is a straightforward interface header.
- Study notes: query entry points are value-based and exception-capable, matching the surrounding C++ wrapper style.

## `sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.cpp`
- Purpose: implements the live-stream `Medium` and stream-iterator bootstrap for the `src.ctf.lttng-live` source.
- Important symbols: `ctf::src::live::CtfLiveMedium::buf()`, `lttng_live_stream_iterator_create_msg_iter()`, `lttng_live_stream_iterator_create()`, `lttng_live_stream_iterator_set_stream_class()`, `lttng_live_stream_iterator::~lttng_live_stream_iterator()`.
- Dependencies/config: uses `readPktProps()` against a temporary live medium to discover the stream class and optional stream instance ID, then instantiates `ctf::src::MsgIter` with a second medium for actual reads.
- Integration role: this mirrors the filesystem plugin’s `Medium`, but sources bytes from relayd through `lttng_live_get_stream_bytes()` and live packet-index state instead of local mmap.
- Risks: `buf()` assumes requests advance monotonically within the current packet and throws `TryAgain` exactly at packet end to force the outer state machine to fetch the next packet index; partial packet fetches are capped by `max_query_size`, so higher layers must tolerate segmented reads.
- Study notes: live streams without embedded stream IDs fall back to `viewer_stream_id`, preserving uniqueness within a viewer session.

## `sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.hpp`
- Purpose: declares the live-stream medium and stream-iterator creation helpers.
- Important symbols: `ctf::src::live::CtfLiveMedium`, `lttng_live_stream_iterator_create()`, `lttng_live_stream_iterator_create_msg_iter()`.
- Dependencies/config: `CtfLiveMedium` derives from the shared `ctf::src::Medium` interface and holds a reference to `lttng_live_stream_iterator`.
- Integration role: provides the byte-source abstraction consumed by the generic CTF message iterator in live mode.
- Risks: `_mLiveStreamIter` is a reference, so this medium’s lifetime must remain strictly nested within its stream iterator’s lifetime.
- Study notes: `_mCurPktBegOffsetInStream` tracks logical stream progress across multiple relay packets, echoing the filesystem medium’s use of `offsetInStream`.

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.cpp`
- Purpose: main implementation of the `src.ctf.lttng-live` source component. It manages viewer sessions/traces/streams, updates metadata and stream inventories, muxes messages across all live streams in timestamp order, and handles queries and component lifecycle.
- Important symbols: state helpers `lttng_live_stream_iterator_set_state()`, session/trace creation helpers, per-stream advancement pipeline `lttng_live_iterator_next_msg_on_stream()`, mux selection helpers `next_stream_iterator_for_trace/session()`, main iterator `lttng_live_msg_iter_next()`, component init/query/finalize entry points, and support/list-sessions queries.
- Dependencies/config: depends on viewer connection/session functions, metadata update functions, `ctf::src::MsgIter`, `muxing::MessageComparator`, and parameter validation for `inputs` plus `session-not-found-action`.
- Integration role: acts as an online scheduler around the generic CTF decoder. It maintains one `ctf::src::MsgIter` per live stream, then globally orders their next messages by timestamp before emitting them downstream.
- Risks: the state machine is subtle. Streams cycle through `ACTIVE_NO_DATA`, `ACTIVE_DATA`, `QUIESCENT`, `QUIESCENT_NO_DATA`, and `EOF`; correctness depends on repeated `CONTINUE` retries and on special handling for “late” discarded packets/events after inactivity beacons. The iterator also explicitly refuses reuse after interruption.
- Study notes: the most important invariant is monotonic downstream timestamps. When a live stream yields a message older than the last emitted message, only discarded-events/packets messages may be rewritten to preserve ordering; anything else is treated as an error.

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-live.hpp`
- Purpose: declares the live source component’s data model, statuses, and public entry points.
- Important symbols: `lttng_live_stream_state`, `lttng_live_stream_iterator`, `lttng_live_metadata`, `lttng_live_trace`, `lttng_live_session`, `lttng_live_component`, `lttng_live_msg_iter`, `lttng_live_iterator_status`, and all major lifecycle/network helper declarations.
- Dependencies/config: connects live viewer protocol pieces (`lttng-viewer-abi.hpp`, `viewer-connection.hpp`) with shared metadata parsing and message iterator types.
- Integration role: provides the ownership graph for live mode: component owns iterator capability, iterator owns sessions, sessions own traces, traces own metadata and stream iterators.
- Risks: many cross-links are weak pointers/references; `active_stream_iter` is manually maintained and asserted on teardown; metadata parser creation is deferred until the first section arrives, so callers must handle absent `traceCls()` until then.
- Study notes: the `format_as()` helpers for stream and iterator states are useful for log readability and indicate this code relies heavily on debug logging to reason about state transitions.

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-viewer-abi.hpp`
- Purpose: declares the on-wire ABI for the LTTng live viewer protocol: commands, status codes, limits, and packed request/response structs.
- Important symbols: enums such as `lttng_viewer_command`, `lttng_viewer_next_index_return_code`, `lttng_viewer_get_packet_return_code`, `lttng_viewer_new_streams_return_code`, `lttng_live_trace_format`; packed structs like `lttng_viewer_cmd`, `lttng_viewer_connect`, `lttng_viewer_index`, `lttng_viewer_trace_packet`, and metadata/session/stream descriptors.
- Dependencies/config: uses `__packed__` layout annotations and fixed-size integer fields, so this file is ABI-critical. Path/name length constants also constrain protocol payload parsing.
- Integration role: live networking code elsewhere must serialize/deserialize exactly these layouts; higher-level state machines in `lttng-live.cpp` interpret the enum values declared here.
- Risks: any layout drift would break protocol compatibility. Variable-length trailing payload structs (`char ...[]`) require careful bounds handling in implementation code not shown here.
- Study notes: `LTTNG_VIEWER_FLAG_NEW_METADATA` and `LTTNG_VIEWER_FLAG_NEW_STREAM` are especially important because they trigger metadata/stream refresh paths in the live iterator.

## `sources/babeltrace/src/plugins/ctf/lttng-live/metadata.cpp`
- Purpose: implements live metadata acquisition and incremental parsing for a live trace.
- Important symbols: `stream_classes_all_have_default_clock_class()`, `borrow_any_clock_class()`, `lttng_live_metadata_update()`, `lttng_live_metadata_create_stream()`.
- Dependencies/config: uses `lttng_live_get_one_metadata_packet()` to accumulate raw metadata, then `lttng_live_metadata::parseSection()` and `ctf_trace_class_configure_ir_trace()` to build/configure the IR trace when enough metadata exists.
- Integration role: this is the gate that turns relay metadata into a usable `TraceCls`/`Trace` for stream iterators. Data streams cannot be decoded until this path succeeds.
- Risks: if no metadata object exists and the session is closed, the trace ends permanently; if stream classes lack default clock classes, live decoding fails because inactivity messages need some clock class. Metadata state transitions among `NEEDED`, `NOT_NEEDED`, and `CLOSED` are central to correctness.
- Study notes: `metadataBuf.empty()` is not always an error. Once a trace already exists, an empty update simply means “no new metadata” and flips the state back to `NOT_NEEDED`.

## `sources/babeltrace/src/plugins/ctf/lttng-live/metadata.hpp`
- Purpose: declares the live metadata helper API.
- Important symbols: `lttng_live_metadata_create_stream()`, `lttng_live_metadata_update()`.
- Dependencies/config: depends only on `lttng-live.hpp`.
- Integration role: used by live session/stream discovery and by the live iterator’s metadata refresh loop.
- Risks: none visible in the interface itself.
- Study notes: the narrow API reflects the design: stream discovery creates the metadata stream object once, then runtime repeatedly calls `lttng_live_metadata_update()` as relay flags indicate new metadata.
