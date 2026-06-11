## `sources/bpf-next/tools/perf/util/probe-file.c`
- Purpose: manages tracefs `kprobe_events`/`uprobe_events`, parses current probe definitions, writes add/delete commands, persists probe caches keyed by build-id, and probes tracefs feature availability from `README`.
- Important symbols: `open_trace_file()`, `probe_file__open[_both]()`, `probe_file__get_rawlist()/get_namelist()`, `probe_file__add_event()`, `probe_file__get_events()`, cache lifecycle `probe_cache__new/open/load/add_entry/commit/filter_purge/show_all_caches`, and feature probes like `probe_type_is_available()` and `multiprobe_event_is_supported()`.
- Dependencies/config: heavy coupling to perf probe types (`probe-event.h`), tracefs mount helpers, build-id cache, namespace switching, `strlist`/`strfilter`, and optional SDT scanning under `HAVE_GELF_GETNOTE_SUPPORT`; behavior also depends on globals like `probe_event_dry_run` and `probe_conf`.
- Integration role: this is the persistence and kernel-interface layer between high-level perf probe commands and tracefs/build-id cache storage; it also synthesizes SDT uprobes into the same cache format used by ordinary probes.
- Risks: many writes only check “short write” by length comparison and convert to generic errors; cache commit truncates then rewrites whole file, so rollback only protects individual entry writes, not earlier truncation; `probe_cache__load()` trusts cache file structure; `scan_ftrace_readme()` uses a static one-time cache, so feature detection will not refresh after mount/kernel changes.
- Study notes: SDT handling builds `p:<group>/<name> path:addr(refctr)` commands and fixes arm64 split stack operands; cache file format is line-oriented with `#` for perf probes, `%` for SDT entries, followed by trace-probe lines.

## `sources/bpf-next/tools/perf/util/probe-file.h`
- Purpose: public interface and data structures for probe-file operations and probe cache management.
- Important symbols: `struct probe_cache_entry`, `struct probe_cache`, `enum probe_type`, `PF_FL_UPROBE`, `PF_FL_RW`, `for_each_probe_cache_entry`.
- Dependencies/config: exported API is mostly gated by `HAVE_LIBELF_SUPPORT`; without it, only a stub `probe_cache__new()` and empty `probe_cache__delete()` remain.
- Integration role: header used by probe discovery/configuration code to open tracefs files, manage cached probe definitions, and query kernel feature support.
- Risks: compile-time feature gating changes available API surface substantially; callers must tolerate `NULL` caches and missing functions in non-libelf builds.
- Study notes: `probe_type` includes formatting support checks (`X`, string, bitfield), not probe transport types.

## `sources/bpf-next/tools/perf/util/probe-finder.c`
- Purpose: converts perf probe specifications plus DWARF/libdw debug info into concrete `probe_trace_event` definitions, available variable lists, reverse mappings, and source line ranges.
- Important symbols: variable conversion pipeline `convert_variable_location/type/fields()` and `find_variable()`, point resolution `find_probe_point_by_line()/by_func()/lazy()`, core walker `debuginfo__find_probe_location()`, event emission `add_probe_trace_event()`, post-pass `fill_empty_trace_arg()`, reverse lookup `debuginfo__find_probe_point()`, range lookup `debuginfo__find_line_range()`, and source resolution `find_source_path()`.
- Dependencies/config: depends on libdw/libdwfl abstractions, DWARF helpers in `dwarf-aux.h`, perf probe syntax/types, `probe_file` feature queries like `immediate_value_is_supported()`/`probe_type_is_available()`, build-id based debuginfod/source lookup, and globals in `probe_conf`/`symbol_conf`.
- Integration role: central semantic layer between user-facing probe expressions (`func:line`, lazy source patterns, `$vars`, field dereferences, casts) and low-level tracefs command strings produced elsewhere.
- Risks: many paths assume partial DWARF quality and fall back heuristically; inline/function-instance handling is complex and can yield multiple candidates; lazy source matching opens source files directly and depends on path reconstruction; several behaviors are conditional on kernel probe type support, so generated argument encodings vary by runtime environment.
- Study notes: `skip_empty_arg` plus `fill_empty_trace_arg()` is a notable trick for multiprobe creation when immediate values are supported; string casts append extra dereference refs and set `user_access` on those refs for `ustring`/user memory paths.

## `sources/bpf-next/tools/perf/util/probe-finder.h`
- Purpose: declarations and working structs for DWARF-backed probe finding.
- Important symbols: constants `MAX_PROBES`, `MAX_PROBE_ARGS`, magic args `PROBE_ARG_VARS`/`$params`, helper `is_c_varname()`, and state structs `probe_finder`, `trace_event_finder`, `available_var_finder`, `line_finder`.
- Dependencies/config: most API is only present under `HAVE_LIBDW_SUPPORT`; otherwise only `is_known_C_lang()` becomes a trivial false macro.
- Integration role: shared contract between probe finder implementation and probe command layers that consume found events, variables, and source line ranges.
- Risks: `is_c_varname()` is intentionally weak (`TODO`), so nontrivial identifiers are not validated here; state structs expose many mutable fields, so caller/setup discipline matters.
- Study notes: `probe_finder` owns `.cfi_eh` but not `.cfi_dbg`, which explains explicit cleanup in the `.c` file.

## `sources/bpf-next/tools/perf/util/pstack.c`
- Purpose: tiny fixed-capacity stack of opaque pointers.
- Important symbols: `pstack__new/delete/empty/remove/push/peek`; internal representation is flexible-array `entries[]` with `top` and `max_nr_entries`.
- Dependencies/config: only basic libc plus perf debug logging.
- Integration role: utility container for other perf subsystems that need lightweight pointer LIFO storage without generic collection overhead.
- Risks: overflow and remove-miss are only logged, not surfaced to caller; `unsigned short` caps capacity and index space; no thread-safety.
- Study notes: `pstack__remove()` preserves order with `memmove()`, so this is stack-like storage with arbitrary deletion support.

## `sources/bpf-next/tools/perf/util/pstack.h`
- Purpose: public API for the pointer stack utility.
- Important symbols: opaque `struct pstack` and the six exported functions.
- Dependencies/config: minimal, just `stdbool.h`.
- Integration role: header isolates users from concrete storage layout in `pstack.c`.
- Risks: API has no error returns for `push/remove`, so users cannot programmatically distinguish overflow/not-found.
- Study notes: intentionally tiny interface; no iteration helpers.

## `sources/bpf-next/tools/perf/util/python.c`
- Purpose: CPython extension module `perf` exposing perf event records, CPU/thread maps, PMUs, evsels/evlists, count values, metric parsing/computation, and selected tracepoint raw-field access.
- Important symbols: Python wrapper types `pyrf_event`, `pyrf_cpu_map`, `pyrf_thread_map`, `pyrf_pmu`, `pyrf_pmu_iterator`, `pyrf_counts_values`, `pyrf_evsel`, `pyrf_evlist`; module methods `tracepoint`, `parse_events`, `parse_metrics`, `pmus`, `metrics`; event decoding path `pyrf_evlist__read_on_cpu()` and counter/metric helpers `evsel__ensure_counts()` and `prepare_metric()`.
- Dependencies/config: large dependency surface on Python C API, perf core types (`evsel`, `evlist`, PMUs, metricgroup, expr), and optional `HAVE_LIBTRACEEVENT` for dynamic tracepoint field attribute lookup on sample events.
- Integration role: scripting/bindings layer letting Python create/select/open perf events, poll mmaps, read counters, parse perf event strings/metrics, and inspect emitted records as Python objects.
- Risks: wrappers often mirror internal perf object lifetimes closely; several constructors clone or reference globally owned objects without deep isolation; `pyrf_event__new()` assumes supported event types and a fixed in-object `union perf_event` size; `counts_values.values` setter does not bounds-check against the fixed 5-slot array beyond Python list length iteration.
- Study notes: tracepoint fields are surfaced lazily via `sample_event.__getattr__`; `pyrf_evlist__from_evlist()` does substantial pointer remapping so cloned metric groups still reference cloned evsels instead of originals.

## `sources/bpf-next/tools/perf/util/rblist.c`
- Purpose: generic ordered container built on Linux `rb_root_cached`.
- Important symbols: `rblist__add_node()`, `rblist__remove_node()`, `rblist__find()`, `rblist__findnew()`, `rblist__init/exit/delete()`, `rblist__entry()`.
- Dependencies/config: requires user-provided callbacks for compare/new/delete; uses kernel rb-tree helpers.
- Integration role: reusable base for perf-specific associative/ordered collections that want cached-leftmost behavior and uniform lifecycle helpers.
- Risks: duplicate inserts return `-EEXIST`; node allocation/deletion semantics are entirely delegated, so callback bugs corrupt container; no locking.
- Study notes: `__rblist__findnew()` combines lookup and optional creation, minimizing duplicated tree-walk logic.

## `sources/bpf-next/tools/perf/util/rblist.h`
- Purpose: declares `struct rblist` and its callback-based API.
- Important symbols: callback hooks `node_cmp`, `node_new`, `node_delete`; inline helpers `rblist__empty()` and `rblist__nr_entries()`.
- Dependencies/config: Linux rb-tree types and `stdbool.h`.
- Integration role: foundational header for custom typed rb-tree wrappers elsewhere in perf.
- Risks: contract assumes node structs embed `struct rb_node`; misuse is unchecked at compile time.
- Study notes: comments describe intended embedding pattern for both node and owning list wrappers.

## `sources/bpf-next/tools/perf/util/record.c`
- Purpose: configures recording-related `evlist`/`evsel` attributes, sampling policy, sample-id behavior, and validates/open-tests candidate event strings.
- Important symbols: leader-sampling helpers `evsel__read_sampler()`, `evsel__config_term_mask()`, `evsel__config_leader_sampling()`, top-level `evlist__config()`, rate handling `record_opts__config_freq()` / `record_opts__config()`, capability probe `evlist__can_select_event()`, and CLI parser `record__parse_freq()`.
- Dependencies/config: depends on event parsing, perf_event_open wrapper, AUX/topdown/mem-loads helpers, `record_opts`, `perf_can_*` capability checks, and sysctl `kernel/perf_event_max_sample_rate`.
- Integration role: sits between command-line/options parsing and actual perf_event_attr programming, normalizing sampling semantics for grouped events and sample-id layout.
- Risks: leader-sampling logic is subtle for AUX/memory/topdown groups and can silently zero frequency/period on non-leaders unless explicitly configured; `evlist__can_select_event()` probes by opening one event on one CPU/pid heuristic and may not reflect all runtime contexts.
- Study notes: `sample_identifier` is forced when auxtrace or heterogeneous sample types require reliable id matching; non-inherited recording is forced when no concrete CPU set exists.

## `sources/bpf-next/tools/perf/util/record.h`
- Purpose: defines `struct record_opts` and small helpers for recording configuration.
- Important symbols: very broad option struct covering inheritance, sample fields, AUX tracing, clocks, buffering, compression, thread synthesis, control FDs, and off-CPU thresholding; helper `record_opts__no_switch_events()`.
- Dependencies/config: shared with command and util layers; includes perf target description.
- Integration role: common configuration payload handed into `evlist__config()` and related record setup paths.
- Risks: many boolean/set-pair fields encode tri-state semantics (`*_set` plus actual value); callers must preserve those conventions.
- Study notes: `sample_id` and `sample_identifier` are distinct knobs; `user_freq`/`user_interval` use sentinel max values to mean “unset”.

## `sources/bpf-next/tools/perf/util/rlimit.c`
- Purpose: raises process resource limits used by perf/BPF workflows.
- Important symbols: `rlimit__bump_memlock()` and `rlimit__increase_nofile()`.
- Dependencies/config: libc `getrlimit/setrlimit`, perf debug logging, enum `rlimit_action`.
- Integration role: defensive runtime setup so perf can create larger BPF maps and more file descriptors.
- Risks: memlock bump uses coarse multiply/divide heuristics rather than requested target sizes; failures are mostly silent except debug logs; `errno` is preserved deliberately in `rlimit__increase_nofile()`.
- Study notes: `rlimit__increase_nofile()` advances state through `NO_CHANGE -> SET_TO_MAX -> INCREASED_MAX`, allowing repeated escalation attempts.

## `sources/bpf-next/tools/perf/util/rlimit.h`
- Purpose: declarations for rlimit helpers and escalation state enum.
- Important symbols: `enum rlimit_action`, `rlimit__bump_memlock()`, `rlimit__increase_nofile()`.
- Dependencies/config: none beyond standard types.
- Integration role: lets callers coordinate repeated NOFILE escalation attempts.
- Risks: header does not include `stdbool.h`, so it relies on transitive inclusion elsewhere.
- Study notes: API is deliberately tiny and stateful only through caller-owned enum value.

## `sources/bpf-next/tools/perf/util/rwsem.c`
- Purpose: perf-side read/write semaphore wrapper over `pthread_rwlock_t`, with optional mutex-based error-check mode.
- Important symbols: `init_rwsem()`, `exit_rwsem()`, `down_read/up_read()`, `down_write/up_write()`.
- Dependencies/config: controlled by `RWS_ERRORCHECK` macro and `perf_singlethreaded` global; annotated with thread-safety suppression macros.
- Integration role: provides a single synchronization abstraction that can become a plain mutex for debugging or a no-op in single-threaded mode.
- Risks: in `perf_singlethreaded` mode locking silently disappears; error-check mode collapses read/write distinction into exclusive mutex semantics, changing performance and behavior characteristics for debugging.
- Study notes: the wrapper is intentionally thin; all policy comes from compile-time macro and global runtime flag.

## `sources/bpf-next/tools/perf/util/rwsem.h`
- Purpose: declaration of perf rw semaphore abstraction and lock annotations.
- Important symbols: `RWS_ERRORCHECK`, `struct rw_semaphore`, and annotated prototypes.
- Dependencies/config: pthreads plus perf `mutex.h` annotations/macros.
- Integration role: allows clang thread-safety annotations without exposing raw pthread APIs across the codebase.
- Risks: no SPDX header comment block beyond include guard; semantics vary substantially with `RWS_ERRORCHECK`.
- Study notes: `LOCKABLE`, `SHARED_LOCK_FUNCTION`, and related macros suggest integration with static thread-safety analysis tooling.

## `sources/bpf-next/tools/perf/util/s390-cpumcf-kernel.h`
- Purpose: shared layout/constants for s390 CPU Measurement Counter Facility raw counter-set data.
- Important symbols: event IDs like `PERF_EVENT_CPUM_CF_DIAG`, `PERF_EVENT_PAI_*`, and packed bitfield structs `cf_ctrset_entry` and `cf_trailer_entry`.
- Dependencies/config: architecture-specific ABI header, consumed by raw-dump/auxtrace code.
- Integration role: defines the binary format perf decodes from s390 counter raw samples and trailer records.
- Risks: bitfield layout is architecture/compiler sensitive; consumers must endian-swap fields explicitly, which visible code does.
- Study notes: counter-set numbering constants (`CPUMF_CTR_SET_*`) map into raw counter naming logic later.

## `sources/bpf-next/tools/perf/util/s390-cpumsf-kernel.h`
- Purpose: shared layout/constants for s390 CPU Measurement Sampling Facility AUX trace pages.
- Important symbols: `S390_CPUMSF_PAGESZ`, `S390_CPUMSF_DIAG_DEF_FIRST`, sample entry structs `hws_basic_entry`, `hws_diag_entry`, `hws_combined_entry`, and trailer `hws_trailer_entry`.
- Dependencies/config: architecture ABI header for AUX decoder.
- Integration role: exact binary schema consumed by `s390-cpumsf.c` when validating, dumping, and synthesizing samples from AUX data.
- Risks: heavy bitfield use plus big-endian on-wire layout require careful byte-swapping and host-endian fixups.
- Study notes: trailer carries descriptor sizes and timestamp/base-clock metadata used for chronological synchronization.

## `sources/bpf-next/tools/perf/util/s390-cpumsf.c`
- Purpose: decodes s390 CPU Measurement Sampling Facility AUX traces during `perf report`, merges them by timestamp with ordinary events, optionally dumps raw data/logs, and synthesizes `PERF_RECORD_SAMPLE` events.
- Important symbols: state structs `s390_cpumsf`/`s390_cpumsf_queue`, dump/validate helpers `s390_cpumsf_validate()/dump()/..._show()`, queue engine `s390_cpumsf_run_decoder()/process_queues()/update_queues()`, sample synthesis `s390_cpumsf_make_event()`, event hooks `s390_cpumsf_process_event()`, `s390_cpumsf_process_auxtrace_event()`, and entrypoint `s390_cpumsf_process_auxtrace_info()`.
- Dependencies/config: depends on perf auxtrace framework, ordered-event delivery, session/machine/sample APIs, s390 ABI headers, config key `auxtrace.dumpdir`, and itrace options in session.
- Integration role: architecture-specific auxtrace backend registered off `PERF_RECORD_AUXTRACE_INFO`, feeding synthesized samples into normal perf session delivery so UI/reporting can treat AUX-derived samples like ordinary ones.
- Risks: timestamp synchronization is page-trailer based, so malformed trailer data can stall or misorder decode; queue/logfile behavior is stateful per CPU; old hardware fallback descriptor sizes are hardcoded by machine family; `data_queued`/pipe handling assumes auxtrace index/event ordering conventions.
- Study notes: decoder only supports a narrow itrace option subset; unsupported itrace features are rejected up front. Loss events from truncated AUX buffers are converted into synthesized auxtrace errors.

## `sources/bpf-next/tools/perf/util/s390-cpumsf.h`
- Purpose: public declarations for s390 cpumsf recording/report integration.
- Important symbols: `s390_cpumsf_recording_init()` and `s390_cpumsf_process_auxtrace_info()`.
- Dependencies/config: forward declarations only.
- Integration role: bridge between generic auxtrace/PMU code and s390-specific implementation.
- Risks: header exposes recording init but implementation is not in this snippet, so consumers must link the broader s390 support set.
- Study notes: minimal surface suggests most logic stays private in the `.c` file.

## `sources/bpf-next/tools/perf/util/s390-sample-raw.c`
- Purpose: s390-specific pretty-printer/validator for raw sample payloads from CPU counter-set and PAI events when dump mode is enabled.
- Important symbols: validators `s390_cpumcfdg_testctr()` and `s390_pai_all_test()`, dumpers `s390_cpumcfdg_dump()`, `s390_pai_all_dump()`, counter naming cache via `get_counter_name()`, and entrypoint `evlist__s390_sample_raw()`.
- Dependencies/config: depends on s390 kernel ABI headers, PMU enumeration APIs, hashmap caching, sample/event structures, and endian helpers.
- Integration role: architecture hook invoked from generic sample-raw dispatch to render opaque raw payloads into readable counter/value output.
- Risks: counter-name cache is static and tied to one PMU pointer; no synchronization; raw validation is heuristic and padding-aware; name lookup depends on PMU event strings containing `event=%x`.
- Study notes: PAI raw payload is decoded as repeated packed `{u16 event_nr, u64 value}` pairs, distinct from counter-set/trailer stream format.

## `sources/bpf-next/tools/perf/util/sample-raw.c`
- Purpose: chooses architecture-specific raw-sample interpreter for an `evlist` based on `perf_env`.
- Important symbols: `evlist__init_trace_event_sample_raw()`.
- Dependencies/config: checks `perf_env__arch()`, `perf_env__cpuid()`, AMD IBS presence, and installs function pointers on `evlist`.
- Integration role: dispatch layer between generic perf session/env setup and platform-specific raw sample printers.
- Risks: selection is string-based and narrow; unsupported architectures simply leave the callback unset.
- Study notes: current visible specializations are s390 and AMD IBS-on-x86.

## `sources/bpf-next/tools/perf/util/sample-raw.h`
- Purpose: declarations for raw sample interpretation hooks.
- Important symbols: `evlist__s390_sample_raw()`, `evlist__amd_sample_raw()`, `evlist__has_amd_ibs()`, `evlist__init_trace_event_sample_raw()`.
- Dependencies/config: forward declarations only.
- Integration role: common header linking generic dispatcher and architecture backends.
- Risks: include guard comment mismatches actual macro name at end.
- Study notes: AMD raw support is declared but not shown in this subset.

## `sources/bpf-next/tools/perf/util/sample.c`
- Purpose: initializes/cleans `perf_sample` instances, lazily allocates register dumps, and fetches sampled instruction bytes from target memory with architecture-aware max lengths.
- Important symbols: `perf_sample__init()`, `perf_sample__exit()`, `perf_sample__user_regs()`, `perf_sample__intr_regs()`, `elf_machine_max_instruction_length()`, `perf_sample__fetch_insn()`.
- Dependencies/config: sample/thread/machine APIs, x86 instruction decoder, elf machine IDs, `thread__memcpy()` and `thread__e_machine()`.
- Integration role: low-level lifetime and decoding helper for the central `perf_sample` abstraction used across event parsing/reporting/scripting.
- Risks: `perf_sample__init(all=false)` only partially initializes fields and assumes caller preserves rest correctly; instruction fetch length is heuristic per architecture and only refined on x86; allocation failures are logged but return nullable structs.
- Study notes: merged callchains are owned by `perf_sample` only when `merged_callchain` is true; register dump structs cache decoded register values for repeated access.

## `sources/bpf-next/tools/perf/util/sample.h`
- Purpose: defines `struct perf_sample` and related substructures for normalized decoded sample data.
- Important symbols: `regs_dump`, `stack_dump`, `sample_read[_value]`, `aux_sample`, `simd_flags`, helpers `sample_read_value_size()`, `next_sample_read_value()`, `sample_read_group__for_each`, `perf_sample__synth_ptr()`.
- Dependencies/config: Linux perf ABI plus forward declarations for perf runtime types.
- Integration role: central data contract used after parsing variable-length perf ring-buffer/file events into a stable in-memory representation.
- Risks: many fields are pointers into original event storage with shorter lifetime than the struct implies; correct ownership requires callers to pair `perf_sample__init/exit()` and avoid extending sample lifetime beyond backing event.
- Study notes: comments are unusually detailed and explain ownership/lifetime semantics; `raw_data` alignment note explains why synthesized data access subtracts 4 bytes.

## `sources/bpf-next/tools/perf/util/scripting-engines/trace-event-perl.c`
- Purpose: embeds a Perl interpreter for `perf script`, maps tracepoint/perf events into Perl callbacks, exposes symbolic/flag metadata, and can generate a starter Perl script for all known events.
- Important symbols: interpreter bootstrap `xs_init()`, metadata definers `define_symbolic_*`/`define_flag_*`, recursive print-format walker `define_event_symbols()`, runtime dispatch `perl_process_tracepoint()`, `perl_process_event_generic()`, `perl_process_event()`, lifecycle `perl_start_script()/flush_script()/stop_script()`, generator `perl_generate_script()`, and exported `perl_scripting_ops`.
- Dependencies/config: Perl embedding API, libtraceevent `tep_*` parsing structures, perf callchain/thread/map/scripting context infrastructure.
- Integration role: one scripting backend under perf’s generic scripting framework, translating resolved tracepoint fields and callchains into Perl-space handlers such as `system::event`, `trace_begin`, `trace_end`, and `process_event`.
- Risks: global interpreter state (`my_perl`, `cur_field_name`, `zero_flag_atom`) is process-global and not thread-safe; handler discovery is stringly typed; generated script unpack formats are tied to struct layouts shown in comments and may drift if C layouts change.
- Study notes: tracepoint handlers receive common fields first, then event-specific fields; when no event-specific Perl callback exists, `trace_unhandled` is used if defined.
