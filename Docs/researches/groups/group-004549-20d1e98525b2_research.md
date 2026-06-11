## `sources/bpf-next/tools/perf/util/cs-etm.c`
- Purpose: main `perf` CoreSight ETM/ETE auxtrace reader/decoder. It parses AUXTRACE metadata, maps trace IDs to CPUs/threads, creates OpenCSD decoders, walks trace packets, and synthesizes `PERF_RECORD_SAMPLE` branch/instruction events.
- Important symbols/config:
  - `struct cs_etm_auxtrace` is the session-global state: queue set, synth options, metadata, TSC conversion, decoding mode flags (`timeless_decoding`, `per_thread_decoding`, `snapshot_mode`, `has_virtual_ts`).
  - `struct cs_etm_queue` is per perf auxtrace queue/buffer state; `traceid_list` maps trace IDs to metadata and `traceid_queues` holds per-trace-channel packet/thread state.
  - `struct cs_etm_traceid_queue` tracks current/previous packets, branch-stack ring buffers, thread/EL state, and the event staging buffer for one trace channel.
  - `cs_etm__process_auxtrace_info_full()` is the entrypoint that parses metadata, configures timestamps, queues AUX fragments, scans `PERF_RECORD_AUX_OUTPUT_HW_ID`, and creates decoders.
  - `cs_etm__process_timestamped_queues()` vs `cs_etm__process_timeless_queues()` implement the two major decode modes.
  - `cs_etm__synth_instruction_sample()` / `cs_etm__synth_branch_sample()` convert decoded packets into perf samples.
- Dependencies:
  - Heavy integration with perf util types: `perf_session`, `auxtrace_queues`, `evsel`, `thread`, `machine`, `map/dso/symbol`, `ordered_events`, `synthetic-events`.
  - Decoder backend via `cs-etm-decoder` / OpenCSD APIs and CoreSight PMU metadata/register definitions from kernel headers.
  - Uses `perf_data` file access and auxtrace index scanning to split AUX buffers by `PERF_RECORD_AUX`.
- Integration role: this is the glue between raw CoreSight trace bytes in `perf.data` and higher-level perf reporting. It also supports branch stack synthesis, instruction-period sampling, timestamp conversion, guest/host map selection, and per-thread/per-cpu trace routing.
- Risks:
  - Many mode combinations (`timeless`, `per_thread`, formatted/unformatted, HW_ID versioning, virtual timestamps) make control flow complex and easy to regress.
  - Trace ID / sink ID linking is correctness-critical; mismatches can silently misattribute packets if assumptions drift.
  - Memory reads for decode (`cs_etm__mem_access`) depend on DSOs/symbol maps being available; missing debug data degrades decode quality.
  - Exception and syscall classification relies on ISA-specific instruction fetch/inspection, which is subtle and architecture-specific.
- Study notes:
  - Start with `cs_etm__process_auxtrace_info_full()`, then follow queue setup, AUX fragment queueing, trace-ID mapping, decoder creation, and finally the timestamped/timeless decode loops.
  - Packet lifecycle matters: flags are set before packet swapping, and `prev_packet` often drives sample generation.
  - Header version 2 behavior is important: metadata may contain legacy IDs, but `AUX_OUTPUT_HW_ID` can override them.

## `sources/bpf-next/tools/perf/util/cs-etm.h`
- Purpose: public/local definitions for CoreSight ETM metadata layout, packet model, exception enums, and feature-gated decoder entrypoints.
- Important symbols/config:
  - Metadata header layout enums: `CS_HEADER_VERSION`, `CS_PMU_TYPE_CPUS`, `CS_ETM_SNAPSHOT`, and `CS_HEADER_CURRENT_VERSION`.
  - Per-architecture metadata block indices for ETMv3, ETMv4, and ETE (`CS_ETM_*`, `CS_ETMV4_*`, `CS_ETE_*`).
  - Packet representation: `struct cs_etm_packet`, `struct cs_etm_packet_queue`, `CS_ETM_PACKET_MAX_BUFFER`.
  - Trace ID constants such as `CORESIGHT_TRACE_ID_VAL_MASK` and `CS_ETM_PER_THREAD_TRACEID`.
  - Exception encodings for ETMv3/ETMv4 and PID-format enum `cs_etm_pid_fmt`.
- Dependencies:
  - Pulls in perf event definitions and Linux bit macros.
  - When `HAVE_CSTRACE_SUPPORT` is enabled, exposes interfaces using OpenCSD `ocsd_ex_level`.
- Integration role: shared contract between the ETM frontend (`cs-etm.c`) and decoder/backend code; also encodes on-disk auxtrace metadata ABI expectations.
- Risks:
  - Enum values are effectively part of the file-format contract; reordering/breakage would corrupt metadata interpretation.
  - `HAS_PARAM()` users depend on these indices and the “append-only” parameter policy described in comments.
- Study notes:
  - The header version comments explain backward compatibility strategy better than the `.c` file.
  - `CS_IS_VALID_TRACE_ID()` documents the legacy-vs-HW_ID packet distinction used during mapping.

## `sources/bpf-next/tools/perf/util/data-convert-bt.c`
- Purpose: converts `perf.data` into CTF traces using Babeltrace writer APIs.
- Important symbols/config:
  - `struct ctf_writer` owns the Babeltrace writer, stream class/clock, per-CPU streams, and cached field types.
  - `struct convert` embeds `perf_tool` callbacks plus conversion stats and optional time-range filtering.
  - `bt_convert__perf2ctf()` is the top-level flow: open session, configure writer/env/streams, process events, flush streams.
  - `add_generic_types()/add_generic_values()` map perf sample fields into CTF payloads.
  - `add_tracepoint_types()/add_tracepoint_values()` mirror libtraceevent tracepoint schemas and payload decoding.
  - `add_bpf_output_*` and `add_callchain_output_values()` emit special raw/BPF and callchain payloads.
- Dependencies:
  - Babeltrace CTF writer/IR APIs are central.
  - Optional libtraceevent support for tracepoint format introspection.
  - perf session/event machinery and time-range parsing.
- Integration role: one of perf’s export backends; it replays perf events through a `perf_tool` and serializes them into a CTF stream model, with one stream per CPU.
- Risks:
  - Many Babeltrace object lifetimes are manual; error paths can leak or double-put if changed carelessly.
  - `get_sample_cpu()` bounds check uses `cpu > cw->stream_cnt`, which is suspicious because equal-to-count would also be out of range.
  - Non-sample export is only partially modeled and pinned to CPU 0, which may not match user expectations.
  - Tracepoint field-name sanitization/deduplication is necessary because CTF identifiers are stricter than kernel trace field names.
- Study notes:
  - The conversion is schema-first: event classes are built before samples are emitted.
  - Pipe mode handling is notable: event descriptions/features may arrive later, so setup is staged across `process_feature_event()` and `process_tracing_data()`.

## `sources/bpf-next/tools/perf/util/data-convert-json.c`
- Purpose: exports `perf.data` samples to a JSON document with headers plus a `samples` array.
- Important symbols/config:
  - `struct convert_json` tracks output `FILE *`, first-element formatting, optional time filtering, and counters.
  - Small JSON helpers (`output_json_string`, `output_json_key_*`, etc.) implement manual pretty-printing and escaping.
  - `process_sample_event()` resolves symbols/callchains and writes one sample object.
  - `output_headers()` serializes perf header/environment metadata.
  - `bt_convert__perf2json()` sets up the session, rejects unsupported modes (`--all`, `--tod`), emits top-level JSON, and processes events.
- Dependencies:
  - perf session/tool framework, symbol/thread/map resolution, time-range parsing.
  - Optional libtraceevent for decoding raw tracepoint fields into string values.
- Integration role: lightweight human/interop export path, compared to the richer CTF backend.
- Risks:
  - JSON is streamed directly to `FILE *`; failures during event processing can leave a partially written document.
  - Callchain resolution depends on symbolization succeeding; unresolved frames still emit IPs but lose symbolic context.
  - Raw tracepoint field export is stringified, so type fidelity is lower than in the CTF exporter.
- Study notes:
  - Sample output uses the evlist’s combined sample type rather than only the current event’s sample type.
  - AUX/auxtrace events are processed into session state, but only normal samples are emitted into JSON.

## `sources/bpf-next/tools/perf/util/data-convert.h`
- Purpose: tiny shared interface for perf-data conversion backends.
- Important symbols/config:
  - `struct perf_data_convert_opts` carries CLI-facing options: `force`, `all`, `tod`, `time_str`.
  - Declares `bt_convert__perf2ctf()` behind `HAVE_LIBBABELTRACE_SUPPORT` and unconditional `bt_convert__perf2json()`.
- Dependencies: standard `stdbool.h`; build-time feature macros control available backends.
- Integration role: common contract between higher-level conversion command code and specific exporters.
- Risks:
  - Minimal interface means backend-specific limitations are not encoded here; callers must know that JSON ignores some flags.
- Study notes:
  - Parameter name `to_ctf` in the JSON prototype is a naming artifact, not a semantic difference.

## `sources/bpf-next/tools/perf/util/data.c`
- Purpose: low-level open/read/write/seek/switch helpers for `perf.data`, including directory-formatted perf data sets and pipe/stdin-stdout handling.
- Important symbols/config:
  - `perf_data__open()` decides between pipe, single file, and directory layouts.
  - `perf_data__create_dir()` / `perf_data__open_dir()` manage `data.N` shard files for directory format.
  - `check_pipe()`, `check_backup()`, `is_dir()` shape open-time behavior.
  - `perf_data__switch()` renames the current file and reopens a new one for rotation/switch-output scenarios.
  - `perf_data__make_kcore_dir()`, `perf_data__kallsyms_name()`, `perf_data__guest_kallsyms_name()` support kernel-symbol sidecar directories.
- Dependencies:
  - Standard POSIX file APIs, `rm_rf_perf_data()`, rlimit helper, perf header magic utilities.
- Integration role: foundational I/O wrapper used by perf session readers/writers and by higher-level utilities like auxtrace loaders.
- Risks:
  - Directory scanning/opening is filename-convention-based (`data.` prefix) and assumes a valid `DIR_FORMAT` feature/version elsewhere.
  - `has_kcore_dir()` compares with `strncmp()` and appears to set `result` directly from the return value, which reads like a likely logic bug.
  - Backup-on-write renames existing output to `.old`; failure handling is user-visible and can surprise automation.
- Study notes:
  - Directory mode is split between the header file `data` and per-CPU/per-thread shard files `data.N`.
  - `use_stdio` is effectively pipe-only; regular files use raw fds.

## `sources/bpf-next/tools/perf/util/data.h`
- Purpose: public definition of perf data file/directory wrappers and their APIs.
- Important symbols/config:
  - `struct perf_data_file` abstracts fd vs `FILE *`, path, size.
  - `struct perf_data` wraps one logical perf data target plus directory metadata (`dir.version`, `dir.files`, `dir.nr`).
  - Inline helpers expose mode/type checks and fd accessors.
  - Declares directory helpers, rotation, size computation, and kcore/kallsyms utilities.
- Dependencies: stdio, unistd, Linux integer types.
- Integration role: shared ABI within perf util code for any component that needs to read/write `perf.data`.
- Risks:
  - `perf_data__is_single_file()` depends on `dir.version == PERF_DIR_SINGLE_FILE`; callers need consistent initialization.
- Study notes:
  - The comments are unusually clear and worth reading before `data.c`; they explain why `path` and `file.path` differ in directory mode.

## `sources/bpf-next/tools/perf/util/db-export.c`
- Purpose: generic object-ID assignment and export orchestration for sending perf analysis data into a database-like sink.
- Important symbols/config:
  - `db_export__*` functions assign monotonically increasing DB IDs to evsels, machines, threads, comms, DSOs, symbols, samples, call paths, and context switches.
  - Callback hooks in `struct db_export` are invoked after IDs are assigned.
  - `db_ids_from_al()` exports DSO/symbol identity from an `addr_location`, synthesizing an `"unknown"` symbol if necessary.
  - `call_path_from_sample()` reconstructs a call path tree from a resolved sample callchain.
  - `db_export__sample()` is the main sample-export coordinator; `db_export__switch()` handles context-switch exports.
- Dependencies:
  - perf object model (`evsel`, `thread`, `machine`, `comm`, `dso`, `symbol`, `addr_location`).
  - callchain/call-path/call-return and thread-stack processors.
- Integration role: abstraction layer for SQL/DB exporters so they can receive normalized object rows with stable IDs and relationships.
- Risks:
  - Export order matters: threads, comms, and main-thread relationships are carefully staged to preserve referential integrity.
  - Mutating symbols by inserting an `"unknown"` symbol into a DSO is a side effect that downstream code must tolerate.
  - Callchain export temporarily overwrites global `callchain_param.order`; this is restored, but it is still shared mutable state.
- Study notes:
  - Distinguish `comm` vs `exec_comm`: the latter groups threads by current executable, not just current thread name.
  - Branch-type export includes synthetic “trace begin / …” and “… / trace end” variants.

## `sources/bpf-next/tools/perf/util/db-export.h`
- Purpose: interface for database exporters and the normalized `export_sample` payload.
- Important symbols/config:
  - `struct export_sample` carries original event/sample pointers plus resolved DB IDs for comm/DSO/symbol/call-path and optional address-side resolution.
  - `struct db_export` is a callback vtable plus ID counters and optional call-return/call-path processors.
  - Declares helper functions for exporting each object category and context switches.
- Dependencies: forward declarations for perf core structs, Linux lists/types.
- Integration role: stable handoff point between perf analysis code and concrete DB backends.
- Risks:
  - Callback implementations must honor the lifetime assumptions of referenced perf objects; this header passes pointers, not copies.
- Study notes:
  - The ID counters live inside the exporter object, so each exporter instance owns its namespace.

## `sources/bpf-next/tools/perf/util/debug.c`
- Purpose: perf-wide debugging/verbosity plumbing, dump helpers, and optional stack dumping.
- Important symbols/config:
  - Global knobs: `verbose`, `dump_trace`, `quiet`, `debug_ordered_events`, `debug_data_convert`, `debug_kmaps`, `debug_peo_args`, `debug_type_profile`.
  - `debug_file()`, `debug_set_file()`, `debug_set_display_time()` control output target and timestamps.
  - `eprintf()`/`veprintf()` and `eprintf_time()` gate logs by verbosity/debug sublevel.
  - `trace_event()` prints raw perf events in hex when `dump_trace` is enabled.
  - `perf_debug_option()` parses `--debug` suboptions; `perf_quiet_option()` suppresses them.
  - `dump_stack()` / `__dump_stack()` attempt symbolized stack dumps, with `backtrace()` fallback.
- Dependencies:
  - UI/browser helpers, color printing, binary printer, symbol/machine/thread resolution, libtraceevent loglevel API when available.
- Integration role: centralized debug backend used by macros in `debug.h` and many util subsystems.
- Risks:
  - Global mutable debug state is process-wide.
  - `__dump_stack()` comments explicitly note async-safety limitations despite signal-handler use.
- Study notes:
  - `perf_debug_setup()` installs wrappers into `libapi_set_print()`, so non-perf library diagnostics route through perf’s verbosity model.

## `sources/bpf-next/tools/perf/util/debug.h`
- Purpose: debug/logging macros and function declarations used throughout perf util code.
- Important symbols/config:
  - Macros `pr_err`, `pr_warning`, `pr_info`, `pr_debug`, `pr_debugN`, `pr_time_N`, `ui__warning_once`, and `pr_debug2_peo`.
  - Declares the global debug variables exported by `debug.c`.
  - Declares stack-dump, debug-option, and print helper APIs.
- Dependencies: stdio/stdarg, Linux compiler helpers, `u64` formatting via included headers.
- Integration role: thin façade over `eprintf*()` to standardize logging style and verbosity handling.
- Risks:
  - Many macros expand to expressions/statements with side effects; callers need typical macro hygiene.
- Study notes:
  - `pr_fmt` override support lets each file namespace its log messages without changing the backend.

## `sources/bpf-next/tools/perf/util/debuginfo.c`
- Purpose: opens DWARF debuginfo for binaries/modules and optionally fetches sources via debuginfod.
- Important symbols/config:
  - `offline_callbacks` configures libdwfl for offline lookup using standard debuginfo search plus build-id ELF lookup.
  - `debuginfo__init_offline_dwarf()` opens a file, creates a `Dwfl`, reports it offline, fetches DWARF, and records build ID/bias.
  - `debuginfo__new()` first tries distro/build-id style debuginfo paths derived from a `dso`, then falls back to the binary itself.
  - `debuginfo__get_text_offset()` locates `.text` via relocation info, mainly for modules.
  - `get_source_from_debuginfod()` is feature-gated and uses elfutils debuginfod client APIs.
- Dependencies:
  - libdw/libdwfl types and functions.
  - perf `dso`, `build-id`, `symbol`, and debug logging helpers.
- Integration role: reusable DWARF acquisition layer for other symbol/probe/source-resolution features.
- Risks:
  - Error paths must balance `dwfl_end()` vs raw `close(fd)`.
  - Fallback behavior means callers may silently get DWARF from the main binary rather than separate debuginfo.
- Study notes:
  - The `distro_dwarf_types` search order is explicit and encodes packaging conventions perf knows about.

## `sources/bpf-next/tools/perf/util/debuginfo.h`
- Purpose: compile-time abstraction for debuginfo support.
- Important symbols/config:
  - Full `struct debuginfo` and real APIs when `HAVE_LIBDW_SUPPORT` is enabled.
  - Stubbed `debuginfo__new/delete/get_text_offset` otherwise.
  - Similar feature-gated wrapper for `get_source_from_debuginfod()`.
- Dependencies: `dwarf-aux.h` only in the libdw-enabled path.
- Integration role: lets callers compile regardless of DWARF/debuginfod availability.
- Risks:
  - Stub behavior returns `NULL`/`-EINVAL`/`-ENOTSUP`; callers must treat lack of support distinctly from runtime failure if they care.
- Study notes:
  - `typedef void Dwarf_Addr;` in the stub path is a compatibility trick so signatures still parse.

## `sources/bpf-next/tools/perf/util/demangle-cxx.cpp`
- Purpose: C++ symbol demangling shim that picks one available backend at build time.
- Important symbols/config:
  - Single exported function `cxx_demangle_sym(const char *str, bool params, bool modifiers)`.
  - Backend priority is `bfd_demangle` first, then `cplus_demangle`, then `abi::__cxa_demangle`, else `NULL`.
  - `DMGL_PARAMS` / `DMGL_ANSI` flags control argument/modifier inclusion for libbfd/libiberty-style demanglers.
- Dependencies:
  - Optional libbfd, libiberty/cplus-demangle, or C++ ABI demangler support.
- Integration role: isolates toolchain/library variation behind one C-callable function.
- Risks:
  - Returned strings are heap-allocated by backend conventions; callers must free them consistently.
  - `__cxa_demangle` path ignores the `params/modifiers` flags because that API has no equivalent controls.
- Study notes:
  - The file is C++ only to use `abi::__cxa_demangle`, but exports a C ABI symbol for the rest of perf.

## `sources/bpf-next/tools/perf/util/demangle-cxx.h`
- Purpose: C/C++ compatible declaration for the C++ demangler wrapper.
- Important symbols/config:
  - `extern "C"` guard and `char *cxx_demangle_sym(const char *str, bool params, bool modifiers);`
- Dependencies: `stdbool.h`.
- Integration role: small interop header between C perf code and the C++ implementation unit.
- Risks:
  - Ownership of the returned string is implicit, not documented in the header itself.
- Study notes:
  - Include guard name differs slightly from file path but is consistent within the file.

## `sources/bpf-next/tools/perf/util/demangle-java.c`
- Purpose: parses and demangles OpenJDK-style Java method signatures.
- Important symbols/config:
  - Internal state machine modes: `MODE_PREFIX`, `MODE_CLASS`, `MODE_FUNC`, `MODE_TYPE`, `MODE_CTYPE`.
  - `base_types[]` maps JVM descriptor letters to human-readable primitive names.
  - `__demangle_java_sym()` performs the descriptor walk and renders classes, arrays, args, and return types.
  - `java_demangle_sym()` finds the return-type suffix, allocates an expanded buffer, optionally omits return type via `JAVA_DEMANGLE_NORET`.
- Dependencies: standard C, `symbol.h`, Linux ctype/kernel helpers.
- Integration role: language-specific demangler used when perf sees Java/JIT-style symbols in this descriptor format.
- Risks:
  - Parser is strict; unexpected descriptor shapes return `NULL`.
  - Buffer sizing is heuristic (`3x` input length), though likely adequate for ordinary descriptors.
- Study notes:
  - It targets OpenJDK mangling, not GCJ.
  - Arrays are accumulated with `[` then appended as `[]` after the element type is rendered.

## `sources/bpf-next/tools/perf/util/demangle-java.h`
- Purpose: declaration and flag definition for Java demangling.
- Important symbols/config:
  - `JAVA_DEMANGLE_NORET` suppresses return-type demangling.
  - Declares `java_demangle_sym(const char *str, int flags)`.
- Dependencies: none beyond the preprocessor.
- Integration role: tiny public interface for Java-specific demangling.
- Risks:
  - Flag space is minimal and undocumented beyond the single macro.
- Study notes:
  - Return is heap-allocated or `NULL`, matching the C++/OCaml demangler style.

## `sources/bpf-next/tools/perf/util/demangle-ocaml.c`
- Purpose: demangles OCaml compiler symbol names from their mangled linker form.
- Important symbols/config:
  - `ocaml_is_mangled()` recognizes symbols starting with `"caml"` followed by an uppercase letter.
  - `ocaml_demangle_sym()` strips the prefix, turns `"__"` into `"."`, and decodes `"$xx"` hex escapes.
- Dependencies: `util/string2.h` for `hex()`, Linux ctype helpers.
- Integration role: language-specific demangler for OCaml-generated native symbols.
- Risks:
  - Assumes lookahead bytes exist when checking `__` and `$xx`; correctness relies on normal OCaml mangling shapes.
  - Only a subset of OCaml mangling rules visible here is supported.
- Study notes:
  - Output is guaranteed not to exceed input length, so allocation is `strlen(sym) + 1`.

## `sources/bpf-next/tools/perf/util/demangle-ocaml.h`
- Purpose: declaration for the OCaml demangler.
- Important symbols/config:
  - Declares `ocaml_demangle_sym(const char *str)`.
- Dependencies: none.
- Integration role: header counterpart to the OCaml demangling implementation.
- Risks:
  - Ownership semantics are implicit rather than documented here.
- Study notes:
  - Matches the simple one-function pattern used by the other demangler headers.
