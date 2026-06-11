## `sources/bpf-next/tools/perf/util/callchain.c`
- Purpose: implements perf callchain parsing, storage, sorting, merging, formatting, and TLS cursor lifecycle. The core data structure is a prefix tree of `struct callchain_node` children in `rb_root_in`, later re-sorted into output rbtrees according to display mode.
- Important symbols/config: global `callchain_param` / `callchain_param_default`; option parsers `parse_callchain_record[_opt]`, `parse_callchain_report_opt`, `perf_callchain_config`; mode registration via `callchain_register_param`; record modes `CALLCHAIN_FP/DWARF/LBR`; `dwarf_callchain_users` side flag.
- Dependencies: tightly coupled to symbol/thread/map resolution (`thread__resolve_callchain`, `map_symbol__copy`, `map__dso`, `dso__short_name`), branch accounting (`branch_type_count`), hist entries, perf sample metadata, and Linux rb/list helpers. Uses `pthread_key_t` for per-thread cursors.
- Integration role: bridges raw sample callchains into `hist_entry->callchain`, supports report/top config parsing, formats display values, and exposes helpers for total hits, branch stats, average cycles, deferred callchain merge, and generic per-node iteration.
- Risks: many global mutable settings mean parsing order matters; comparison semantics depend on global `callchain_param.key`; branch statistic handling is subtle and split across “from” vs “to” frames; tree split/merge code is allocation-heavy and error paths are easy to get wrong; several helpers assume caller already committed/reset the cursor correctly.
- Study notes: focus on `append_chain`/`split_add_child` for tree construction, `sort_chain_*` for report ordering, and `match_chain_*` for aggregation identity. `match_chain_dso_addresses` intentionally compares DSO-relative addresses, not absolute IPs.

## `sources/bpf-next/tools/perf/util/callchain.h`
- Purpose: declares the public ABI for perf callchain handling, including data structures for nodes, roots, cursor streams, display parameters, and formatting helpers.
- Important symbols/config: `struct callchain_param`, `struct callchain_node`, `struct callchain_root`, `struct callchain_list`, `struct callchain_cursor[_node]`; enums for record mode, chain mode/order/key/value; help-string macros for CLI text.
- Dependencies: includes `map_symbol.h`, `branch.h`, Linux list/rbtree types, and forward declarations for `thread`, `evsel`, `hist_entry`, `record_opts`, `perf_sample`.
- Integration role: shared contract between sampling, symbolization, hist/report code, and architecture hooks like `arch_skip_callchain_idx` / `arch__add_leaf_frame_record_opts`.
- Risks: several inline helpers assume initialized structures; `callchain_cursor_snapshot` is shallow and intentionally reuses storage; ABI consumers must honor ownership rules around `map_symbol` references and TLS cursor reuse.
- Study notes: `callchain_init`, `callchain_cumul_hits`, and `callchain_cumul_counts` encode invariants used throughout `callchain.c`. `branch_callstack` and `value` fields explain report formatting behavior.

## `sources/bpf-next/tools/perf/util/cap.c`
- Purpose: capability probing utility for perf, checking whether the current process has a specific Linux capability.
- Important symbols/config: `perf_cap__capable(int cap, bool *used_root)`; uses `_LINUX_CAPABILITY_VERSION_3` and retries `capget` when kernel adjusts header version.
- Dependencies: raw `syscall(SYS_capget)`, `geteuid`, Linux capability structs, and debug logging.
- Integration role: central helper for privilege-sensitive perf features that prefer capability checks over a blanket root check.
- Risks: fallback to `geteuid() == 0` loses per-capability precision; handling only versions 1 and 3 means behavior depends on kernel/userspace header compatibility; caller must pass non-NULL `used_root`.
- Study notes: the bit extraction logic switches to `data[1].effective` for capabilities >= 32 only when V3 is available.

## `sources/bpf-next/tools/perf/util/cap.h`
- Purpose: small public header for capability support.
- Important symbols/config: fallback definitions for `CAP_SYSLOG`, `CAP_PERFMON`, `CAP_BPF`; prototype for `perf_cap__capable`.
- Dependencies: `<linux/capability.h>` and `<stdbool.h>`.
- Integration role: isolates newer capability IDs so older build environments can still compile perf.
- Risks: header only normalizes constant availability; runtime support still depends on kernel semantics.
- Study notes: the fallback IDs are ABI-relevant because perf may compile on old libc/kernel headers but target newer kernels.

## `sources/bpf-next/tools/perf/util/capstone.c`
- Purpose: Capstone-based disassembly backend for perf annotate and instruction printing, with optional `dlopen` indirection.
- Important symbols/config: wrapper functions `perf_cs_open/option/disasm/free/close`; `capstone_init`; `capstone__fprintf_insn_asm`; `symbol__disassemble_capstone`; PowerPC fallback `symbol__disassemble_capstone_powerpc`.
- Dependencies: Capstone C API, perf annotate/disasm/map/symbol/thread machinery, `dso__read_symbol`, namespace-aware file access, and optional `LIBCAPSTONE_DLOPEN`.
- Integration role: provides in-process disassembly when available, enriches x86 operands with resolved symbol names, and builds `disasm_line` lists consumed by annotation UI/sort logic.
- Risks: architecture support is partial; x86-specific detail printing depends on `CS_OPT_DETAIL`; mid-stream decode failures discard all generated lines and fall back to objdump; PowerPC path currently stores raw 32-bit words rather than real Capstone-decoded text.
- Study notes: `print_capstone_detail` resolves RIP-relative globals only; `symbol__disassemble_capstone` refuses to run when external `objdump_path` is configured, preserving existing tool preference.

## `sources/bpf-next/tools/perf/util/capstone.h`
- Purpose: public declaration layer for the Capstone integration, with compile-time stubs when Capstone support is absent.
- Important symbols/config: prototypes for `capstone__fprintf_insn_asm`, `symbol__disassemble_capstone`, `symbol__disassemble_capstone_powerpc`; `HAVE_LIBCAPSTONE_SUPPORT` gating.
- Dependencies: standard integer/stdio types plus forward declarations for perf types.
- Integration role: lets callers invoke disassembly uniformly without scattering `#ifdef HAVE_LIBCAPSTONE_SUPPORT`.
- Risks: stubbed builds silently return `-1`, so callers must handle fallback paths correctly.
- Study notes: the header exposes only high-level entry points; Capstone handle management stays private in `capstone.c`.

## `sources/bpf-next/tools/perf/util/cgroup.c`
- Purpose: cgroup utility layer for perf event selection, expansion, lookup by id, and environment population.
- Important symbols/config: globals `nr_cgroups`, `cgrp_event_expanded`; constructors/refcount ops `cgroup__new/get/put`; CLI parsing `parse_cgroups`; wildcard expansion `evlist__expand_cgroup`; ID lookup tree `cgroup__findnew`, `cgroup__find`, `read_all_cgroups`.
- Dependencies: cgroupfs mount discovery, `evlist`/`evsel` cloning, metrics copying, regex/NFTW traversal, refcounts, `perf_env` cgroup tree locking, optional file-handle based cgroup ID extraction.
- Integration role: binds cgroups to events for stat/record scenarios, duplicates event lists per matched cgroup, and stores cgroup metadata in `perf_env` for trace decoding/reporting.
- Risks: global `nr_cgroups` state is order-sensitive; expansion clones event graphs and leader links manually; cgroups may disappear between discovery and open; regex matching is on full discovered list and can be expensive; `__cgroup__findnew` orders rb nodes with larger IDs to the left, which is unusual but internally consistent.
- Study notes: `list_cgroups` vs `match_cgroups` separates literal and regex workflows. The one-cgroup-to-many-events case in `parse_cgroups` intentionally shares a refcounted `struct cgroup`.

## `sources/bpf-next/tools/perf/util/cgroup.h`
- Purpose: declaration surface for cgroup handling.
- Important symbols/config: `struct cgroup` contains rb node, stable numeric id, name, open fd, and refcount; exported globals `nr_cgroups`, `cgrp_event_expanded`.
- Dependencies: `util/env.h`, Linux refcount/rbtree types, and forward declarations for `evlist`, `option`.
- Integration role: shared interface for CLI parsing, event setup, and perf environment metadata consumers.
- Risks: callers must respect ownership via `cgroup__get/put`; `fd` validity depends on whether object was created with `do_open`.
- Study notes: `read_cgroup_id` is stubbed out when `HAVE_FILE_HANDLE` is absent, so code must tolerate unavailable stable IDs.

## `sources/bpf-next/tools/perf/util/clockid.c`
- Purpose: parses perf `--clockid` options and reports textual clock names.
- Important symbols/config: static `clockids[]` alias map; `parse_clockid`; `clockid_name`; fallback definitions for `CLOCK_MONOTONIC_RAW`, `CLOCK_BOOTTIME`, `CLOCK_TAI`.
- Dependencies: `record_opts`, parse-options, `clock_getres`, and UI warning/debug infrastructure.
- Integration role: populates `record_opts.use_clockid`, selected `clockid`, and measured `clockid_res_ns` for perf recording.
- Risks: numeric parsing accepts arbitrary integer IDs and only validates via `clock_getres`; option cannot be set twice; warnings are user-facing but failures leave some state partially touched before reset of `use_clockid`.
- Study notes: accepted names include both canonical and short aliases (`monotonic`/`mono`, `realtime`/`real`).

## `sources/bpf-next/tools/perf/util/clockid.h`
- Purpose: header for clockid parsing/name lookup.
- Important symbols/config: `parse_clockid`, `clockid_name`.
- Dependencies: `<time.h>` and forward declaration of `struct option`.
- Integration role: small shared interface for record option parsing.
- Risks: none in header itself; behavior is entirely in `clockid.c`.
- Study notes: minimal ABI surface.

## `sources/bpf-next/tools/perf/util/cloexec.c`
- Purpose: runtime probe for whether `perf_event_open` supports `PERF_FLAG_FD_CLOEXEC`.
- Important symbols/config: static cached `flag`, `perf_flag_probe`, exported `perf_event_open_cloexec_flag`.
- Dependencies: `sys_perf_event_open`, `sched_getcpu`, perf event attr ABI, error formatting, and `WARN_ONCE`.
- Integration role: centralizes feature detection so perf can pass the cloexec flag only on kernels that accept it.
- Risks: probe depends on error-code interpretation (`EINVAL`, `EBUSY`, `EACCES`); static cache is unsynchronized but effectively benign; fallback path changes pid from `-1` to `0` to avoid access denials affecting detection.
- Study notes: the probe compares behavior with and without the flag to distinguish “flag unsupported” from broader perf_event_open failures.

## `sources/bpf-next/tools/perf/util/cloexec.h`
- Purpose: declaration for cloexec flag probing.
- Important symbols/config: `perf_event_open_cloexec_flag`.
- Dependencies: none beyond standard inclusion.
- Integration role: used by perf event open call sites.
- Risks: callers must treat a return value of `0` as “do not pass the flag”.
- Study notes: tiny feature-detection shim.

## `sources/bpf-next/tools/perf/util/color.c`
- Purpose: ANSI color formatting helpers with tty/pager auto-detection and percentage-based severity coloring.
- Important symbols/config: global `perf_use_color_default`; core helpers `color_vsnprintf`, `color_vfprintf`, `color_snprintf`, `color_fprintf`; policy helpers `get_percent_color`, `percent_color_*`, `value_color_snprintf`.
- Dependencies: pager detection, `isatty`, kernel `scnprintf`/`vscnprintf`, and math `fabs`.
- Integration role: common formatting backend for perf TUI/CLI output, including callchain percentage printing.
- Risks: global color state is lazily initialized and process-wide; buffer-return lengths exclude escape codes only in some paths, so callers must understand semantics; stdout vs arbitrary `FILE *` tty detection differs between snprintf and fprintf variants.
- Study notes: thresholds are simple constants from `color.h`: normal below `0.5`, green above `0.5`, red at `>= 5.0`.

## `sources/bpf-next/tools/perf/util/color.h`
- Purpose: public color constants and formatter prototypes.
- Important symbols/config: ANSI escape macros, `COLOR_MAXLEN`, thresholds `MIN_GREEN`/`MIN_RED`, exported `perf_use_color_default`.
- Dependencies: stdio/stdarg and compiler attributes.
- Integration role: shared formatting contract across perf output code.
- Risks: hardcoded ANSI sequences assume terminal support; policy toggling lives elsewhere.
- Study notes: `perf_config_colorbool` is declared here but implemented in `color_config.c`.

## `sources/bpf-next/tools/perf/util/color_config.c`
- Purpose: parses color-related config values into an enable/disable/auto decision.
- Important symbols/config: `perf_config_colorbool`.
- Dependencies: `perf_config_bool`, pager detection, `isatty`, `TERM`, and case-insensitive string comparisons.
- Integration role: config parser used by broader perf configuration handling.
- Risks: only rejects `TERM=dumb`; other limited terminals still count as color-capable; missing/true values default to auto rather than unconditional enable.
- Study notes: `stdout_is_tty` can be supplied by callers to avoid repeated `isatty(1)` checks.

## `sources/bpf-next/tools/perf/util/comm.c`
- Purpose: interned command-name string storage for `struct comm`, reducing duplication and providing reference-counted lifetime management.
- Important symbols/config: hidden `struct comm_str` with RC checking; global store `_comm_strs`; lookup/insert `comm_strs__findnew`; public `comm__new`, `comm__override`, `comm__free`, `comm__str`.
- Dependencies: pthread one-time init, rw semaphores, `bsearch`, `reallocarray`, Linux refcounts, and `internal/rc_check.h`.
- Integration role: backs task/comm tracking with shared immutable command strings while preserving per-comm metadata like `start` and `exec`.
- Risks: concurrency is subtle around array removal when refcount drops to one; the sorted array must remain strictly ordered for `bsearch`; RC-check wrappers add correctness checks but also complexity.
- Study notes: `comm_strs__remove_if_last` drops the array’s owning reference when only the intern table still points at a string, allowing cleanup of unused command names.

## `sources/bpf-next/tools/perf/util/comm.h`
- Purpose: public `struct comm` definition and lifecycle APIs.
- Important symbols/config: `struct comm` includes interned `comm_str`, start timestamp, list hook, `exec` flag, and tool-specific `priv/db_id` union.
- Dependencies: Linux list/types and `bool`.
- Integration role: standard perf representation for a command name over time.
- Risks: consumers should not assume `comm__str()` storage is independently owned; `priv/db_id` is explicitly tool-specific and not generic state.
- Study notes: header hides the intern table implementation behind `struct comm_str`.

## `sources/bpf-next/tools/perf/util/compress.h`
- Purpose: compile-time abstraction for gzip, lzma, and zstd compression/decompression helpers.
- Important symbols/config: gzip/lzma detection APIs; `struct zstd_data`; zstd stream init/fini/compress/decompress entry points; stub fallbacks when features are not built.
- Dependencies: optional `zstd.h`, feature macros `HAVE_ZSTD_SUPPORT`, `HAVE_ZLIB_SUPPORT`, `HAVE_LZMA_SUPPORT`.
- Integration role: shared compression interface for perf data file handling and streamed record compression.
- Risks: stub implementations often return `0` or `false`, so callers must distinguish “unsupported” from “success with empty result”; the `process_header` callback in zstd compression is ABI-significant for record framing.
- Study notes: only declarations are visible here; actual compression semantics depend on out-of-scope implementation files.

## `sources/bpf-next/tools/perf/util/config.c`
- Purpose: full perf config parser/loader and config-set collector, including defaults for multiple subsystems.
- Important symbols/config: global `stat_config`, `buildid_dir`, `config_set`; parser pipeline `perf_parse_file` -> callback; typed parsers `perf_config_u64/int/u8/bool`; default dispatch `perf_default_config`; config-set constructors and iterators; `set_buildid_dir`, `perf_config_scan`, `perf_config_get`.
- Dependencies: file I/O, env vars, path helpers, subcmd/system path helpers, and many subsystem-specific callbacks (`perf_callchain_config`, `perf_hist_config`, `addr2line_configure`, stat config, build-id config).
- Integration role: central config ingestion point for perf, supporting system config, per-user config, exclusive config files, and an in-memory structured representation for later rewrites/queries.
- Risks: parser is handwritten and stateful; malformed quoting/escapes abort the file; `perf_config_set__init` appears to leave `ret` as `-1` even after successful loads, though callers currently ignore that result in visible code; global parser state (`config_file_name`, line number, etc.) is not thread-safe.
- Study notes: config keys are section/item pairs normalized to lowercase section names; unit suffixes `k/m/g` apply to integer parsers. Ownership tracking via `from_system_config` is preserved per section/item.

## `sources/bpf-next/tools/perf/util/config.h`
- Purpose: declarations for perf config parsing, querying, and the structured `perf_config_set`.
- Important symbols/config: `struct perf_config_item`, `perf_config_section`, `perf_config_set`; callback typedef `config_fn_t`; helpers/macros to iterate section/item pairs.
- Dependencies: Linux list support and boolean/types from included headers.
- Integration role: shared config ABI for perf subsystems and tooling that need to load, inspect, or mutate config content.
- Risks: iteration macros expand to nested loops, so callback early-exit behavior must use `goto`/flags rather than plain `break`.
- Study notes: `perf_config__set_variable` is declared here but not implemented in the visible subset.

## `sources/bpf-next/tools/perf/util/copyfile.c`
- Purpose: file copy helpers, including namespace-aware copies and offset-based copying via `mmap` + `pwrite`.
- Important symbols/config: `copyfile_offset`, `copyfile_mode_ns`, `copyfile_ns`, `copyfile_mode`, `copyfile`; slow path `slow_copyfile` for zero-sized/proc-like files.
- Dependencies: namespace enter/exit helpers, `mmap`, `mkstemp`, `link`, `pread/pwrite`, and global `page_size` from internal lib support.
- Integration role: utility for copying binaries or proc/sysfs-backed files into perf-managed outputs while respecting mount namespaces.
- Risks: `copyfile_offset` unmaps using mutated `off_in + size`, which makes reasoning about length fragile; the temp-file naming logic manually shifts the basename to insert a dot; `link(tmp, to)` requires same filesystem and fails across mounts.
- Study notes: zero-size files are treated as stream-like and copied line-by-line, which is typical for procfs semantics.

## `sources/bpf-next/tools/perf/util/copyfile.h`
- Purpose: header for copyfile helpers.
- Important symbols/config: prototypes for full-file, mode-preserving, namespace-aware, and offset-based copy operations.
- Dependencies: Linux types, `mode_t`, `loff_t`, `struct nsinfo`.
- Integration role: utility surface for other perf modules needing simple copy semantics.
- Risks: return values are raw `0/-1`; callers need errno or context for diagnostics.
- Study notes: no ownership/state hidden here.

## `sources/bpf-next/tools/perf/util/counts.c`
- Purpose: allocation and reset helpers for per-CPU/per-thread counter storage associated with an `evsel`.
- Important symbols/config: `perf_counts__new/delete/reset`; `evsel__alloc_counts`, `evsel__free_counts`, `evsel__reset_counts`.
- Dependencies: `xyarray`, `perf_cpu_map`, `perf_thread_map`, `evsel`, and `zalloc`.
- Integration role: creates the backing storage for sampled/counting values and a parallel boolean “loaded” matrix.
- Risks: memory shape depends directly on cpu/thread map sizes; callers must keep those maps stable for the lifetime of allocated counts.
- Study notes: `perf_counts` bundles two arrays: actual `perf_counts_values` and per-cell load-state flags.

## `sources/bpf-next/tools/perf/util/counts.h`
- Purpose: declarations and inline accessors for `struct perf_counts`.
- Important symbols/config: `struct perf_counts { scaled, values, loaded }`; inline accessors `perf_counts()`, `perf_counts__is_loaded`, `perf_counts__set_loaded`.
- Dependencies: `internal/xyarray.h`, `perf/evsel.h`, Linux integer types.
- Integration role: common API used by event-reading code to fill and query counter cells.
- Risks: inline accessors assume valid indices and allocated arrays.
- Study notes: `scaled` is stored per-counts object, not per cell.

## `sources/bpf-next/tools/perf/util/cpumap.c`
- Purpose: CPU map creation/printing/topology-adjacent helpers, including decoding serialized perf CPU map records and building aggregation maps.
- Important symbols/config: `cpu_map__new_data` for CPUS/MASK/RANGE record formats; `perf_cpu_map__empty_new`; `cpu_aggr_map__new`; topology readers `cpu__get_socket_id/die_id/cluster_id/core_id/node`; global max CPU/node discovery and online map cache.
- Dependencies: sysfs helpers, internal `perf_cpu_map` alloc/get APIs, bitmap helpers, rc-check accessors, and Linux directory/sysfs traversal.
- Integration role: converts ABI cpu map payloads from perf.data, supplies human-readable list/mask printers, and computes aggregation identities used by stat/report paths.
- Risks: several globals (`max_cpu_num`, `cpunode_map`, cached online map) are lazily initialized and not strongly synchronized; deserialization rejects values above `INT16_MAX`; `cpu__setup_cpunode_map` trusts sysfs directory contents heavily.
- Study notes: `perf_record_cpu_map_data__read_one_mask` contains 32-bit vs 64-bit host-word handling, which is important for on-disk compatibility. `cpu_map__snprint` compresses contiguous CPU ranges; `cpu_map__snprint_mask` emits hexadecimal masks grouped every 32 bits.

## `sources/bpf-next/tools/perf/util/cpumap.h`
- Purpose: public API for CPU maps and aggregation identifiers.
- Important symbols/config: `struct aggr_cpu_id`, `struct cpu_aggr_map`, aggregation constructors (`aggr_cpu_id__socket/die/cluster/core/cpu/node/global`), and map creation/printing helpers.
- Dependencies: `perf/cpumap.h`, stdio, `bool`.
- Integration role: shared contract between perf stat aggregation logic, topology helpers, and perf.data CPU map decoding.
- Risks: “empty” aggregation is represented by all `-1` fields and must be handled explicitly by callers.
- Study notes: `cpu_map__is_dummy` documents the special `-1` single-entry map used for pid-scoped events.

## `sources/bpf-next/tools/perf/util/cputopo.c`
- Purpose: builds higher-level CPU, NUMA, and hybrid-PMU topology summaries from sysfs and PMU metadata.
- Important symbols/config: `cpu_topology__new/delete`, `online_topology`, `cpu_topology__smt_on`, `cpu_topology__core_wide`; `numa_topology__new/delete`; `hybrid_topology__new/delete`.
- Dependencies: sysfs mountpoint, `perf_cpu_map`, PMU enumeration (`perf_pmus__scan_core`), uname checks for die-topology support, and `zalloc`.
- Integration role: provides topology abstractions for scheduling/aggregation/report logic, especially around SMT completeness, package/die/core groupings, NUMA node memory, and hybrid CPU classes.
- Risks: topology strings are deduplicated by raw string equality, so ABI formatting changes could affect uniqueness; die support is architecture/path gated; failures in the middle of sysfs traversal tear down the whole topology object.
- Study notes: `cpu_topology__core_wide` checks whether user-selected CPUs either include all SMT siblings of a core or none, which is a useful semantic flag for record configuration.

## `sources/bpf-next/tools/perf/util/cputopo.h`
- Purpose: topology data structure definitions and exported constructors/helpers.
- Important symbols/config: `struct cpu_topology`, `struct numa_topology[_node]`, `struct hybrid_topology[_node]`, plus APIs described above.
- Dependencies: Linux integer types.
- Integration role: shared interface for consumers needing summarized topology rather than raw sysfs files.
- Risks: the stored CPU list strings are ABI-derived text, not parsed normalized sets.
- Study notes: comments document the sysfs source paths and expected string formats, which is valuable for downstream interpretation.

## `sources/bpf-next/tools/perf/util/cs-etm-base.c`
- Purpose: non-OpenCSD parts of CoreSight ETM auxtrace processing, mainly auxtrace-info validation and metadata printing.
- Important symbols/config: format-string tables for global and per-CPU metadata; `cs_etm__process_auxtrace_info`; version-specific printers `cs_etm__print_cpu_metadata_v0/v1`; support for ETMv3, ETMv4, and ETE magic values.
- Dependencies: `cs-etm.h`, perf auxtrace event ABI, `dump_trace`, and the out-of-scope `cs_etm__process_auxtrace_info_full`.
- Integration role: performs cheap header sanity checks and optional human-readable dumps before delegating to the full decoder that requires OpenCSD.
- Risks: format tables are indexed by enum values and depend on exact header layout; unknown header versions or magic values abort processing; printing goes to `stdout`, so this is diagnostic rather than library-pure.
- Study notes: version 1 and 2 share the same print path; version 2 differs only in bit flags per the comment.

## `sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.c`
- Purpose: OpenCSD-backed ETM/PTM/ETE decoder wrapper that turns raw trace bytes into perf packet queues or textual packet dumps.
- Important symbols/config: `struct cs_etm_decoder`; creation/destruction `cs_etm_decoder__new/free`; `cs_etm_decoder__process_data_block`; reset and memory callbacks; protocol-specific config generation for ETMv3/ETMv4/ETE; packet buffering for ranges, discontinuities, exceptions, timestamps, and PE context.
- Dependencies: OpenCSD C API, CoreSight PMU trace ID masks, perf `cs_etm_queue` / `cs_etm_packet_queue`, Linux list/zalloc helpers, and decoder-side time conversion helpers from `cs-etm.h`.
- Integration role: the main streaming decode engine between AUX trace bytes and perf’s higher-level synthesized instruction/timestamp model. It also supports a print-only mode for diagnostic packet dumping.
- Risks: timestamp synthesis is heuristic (`INSTR_PER_NS = 10`) and intentionally approximate; queue overflow returns WAIT/fatal states that callers must honor; protocol selection is manual and unsupported protocols fail hard; correctness depends on matching trace metadata to the created OpenCSD decoder.
- Study notes: `prev_return` preserves OpenCSD backpressure state across calls. `cs_etm_decoder__do_hard_timestamp` and `__do_soft_timestamp` are key for understanding how perf timestamps instruction ranges without per-instruction hardware timestamps.

## `sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.h`
- Purpose: public interface and trace-parameter structs for the ETM decoder wrapper.
- Important symbols/config: protocol enums (`CS_ETM_PROTO_*`), operation enum (`PRINT` vs `DECODE`), per-protocol register bundles, `struct cs_etm_decoder_params`, and public decoder APIs.
- Dependencies: OpenCSD type headers and Linux integer types.
- Integration role: caller-facing ABI for constructing decoders from auxtrace metadata and feeding trace blocks into them.
- Risks: correct register population is protocol-specific; wrong `operation` or `formatted/fsyncs/hsyncs/frame_aligned` flags will misconfigure OpenCSD.
- Study notes: `cs_etm_mem_cb_type` is the bridge for memory reads during decode, and its signature includes trace channel ID and memory-space information, which matters for correct instruction fetch emulation.
