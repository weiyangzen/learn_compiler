## `sources/bpf-next/tools/perf/util/metricgroup.c`
- Purpose: builds `perf stat` metric groups from PMU metric tables, resolves metric expressions and references, parses required events, and attaches `metric_expr` lists to `evlist->metric_events`.
- Important symbols: `metricgroup__lookup`, `metricgroup__for_each_metric`, `metricgroup__parse_groups`, `parse_groups`, `parse_ids`, `setup_metric_events`, `metric__new/__free`, `resolve_metric`, `add_metric`, `metricgroup__copy_metric_events`. Internal `struct metric` is the construction-time object; public runtime objects are `metric_event` and `metric_expr`.
- Dependencies/integration: heavily coupled to `expr` ID parsing, `pmu_metrics_table`, `perf_pmus`, `evlist/evsel`, parse-events (`__parse_events`), SMT/NMI-watchdog state, and tool PMU pseudo-events. It converts metric IDs into event strings with encoded `metric-id=` qualifiers so later lookup can map parsed evsels back to expression IDs.
- Risks/study notes: recursion detection is explicit but reference expansion is still complex; metric sharing/subset reuse depends on modifier/PMU equality and `expr__subset_of_ids`; group/no-group policy is influenced by watchdog/SMT constraints and may silently change event layout; many ownership transfers (`metric_refs`, `metric_events`, spliced evlists) make lifetime bugs a key review area.

## `sources/bpf-next/tools/perf/util/metricgroup.h`
- Purpose: public interface and data model for metric-group handling.
- Important symbols: `struct metric_event` (RB-tree node keyed by `evsel`), `struct metric_ref` (referenced metric metadata), `struct metric_expr` (render-time metric expression plus event/ref arrays), and APIs such as `metricgroup__parse_groups`, `metricgroup__for_each_metric`, `metricgroup__copy_metric_events`.
- Dependencies/integration: depends on `pmu-events/pmu-events.h` table types and forward declarations from `evlist`, `evsel`, `rblist`, and `cgroup`.
- Risks/study notes: `metric_events` and `metric_refs` are NULL-terminated arrays, so callers must preserve terminators; `metric_expr` stores borrowed `const char *` strings for many fields, so provenance matters.

## `sources/bpf-next/tools/perf/util/mmap.c`
- Purpose: wraps perf ring-buffer mmap setup/teardown, optional AIO/compression staging buffers, auxtrace mmap hooks, and affinity-mask construction.
- Important symbols: `mmap__mmap_len`, `mmap__mmap`, `mmap__munmap`, `perf_mmap__push`, AIO helpers (`perf_mmap__aio_*`), weak auxtrace hooks, and `mmap_cpu_mask__scnprintf`.
- Dependencies/integration: sits between generic `perf_mmap` core, optional `libnuma`/AIO, auxtrace backends, zstd compression, and CPU topology helpers (`cpu__get_node`, `cpu_map__online`).
- Risks/study notes: multiple feature-gated code paths can diverge in behavior; error unwinding is partial and relies on caller cleanup; NUMA binding and auxiliary mmap setup can fail after the main ring buffer exists; `perf_mmap__push` handles wraparound manually and is sensitive to head/start/end invariants.

## `sources/bpf-next/tools/perf/util/mmap.h`
- Purpose: declares perf mmap wrapper structures and APIs.
- Important symbols: `struct mmap` embeds `struct perf_mmap`, `auxtrace_mmap`, optional AIO state, `affinity_mask`, compressed staging buffer pointer, and associated file/zstd state; `struct mmap_params` carries perf/auxtrace/AIO/compression settings.
- Dependencies/integration: imports `<internal/mmap.h>`, auxtrace, compression, AIO, and CPU-map types.
- Risks/study notes: layout varies with `HAVE_AIO_SUPPORT`; callers must pair `mmap__mmap`/`mmap__munmap` and treat `affinity_mask.bits` as owned heap memory.

## `sources/bpf-next/tools/perf/util/mutex.c`
- Purpose: thin pthread mutex/condvar wrappers with centralized error logging and optional process-shared or recursive initialization.
- Important symbols: `mutex_init`, `mutex_init_pshared`, `mutex_init_recursive`, `mutex_lock/unlock/trylock`, `cond_init`, `cond_wait/signal/broadcast`, and internal `check_err`.
- Dependencies/integration: uses pthread primitives plus perf debug logging; no higher-level perf coupling beyond the wrapper API.
- Risks/study notes: functions log errors but generally do not propagate them, so failures are observational rather than recoverable; debug builds request `PTHREAD_MUTEX_ERRORCHECK`, while recursive init overwrites mutex type choice.

## `sources/bpf-next/tools/perf/util/mutex.h`
- Purpose: exposes lock/cond wrappers and compiler thread-safety annotation macros.
- Important symbols: attribute macros like `GUARDED_BY`, `LOCKABLE`, `EXCLUSIVE_LOCK_FUNCTION`, `NO_THREAD_SAFETY_ANALYSIS`; `struct mutex`, `struct cond`; mutex/cond API declarations.
- Dependencies/integration: uses `__has_attribute` to degrade annotations away on unsupported compilers.
- Risks/study notes: annotations are compile-time documentation only; behavior differs significantly depending on compiler support and `NDEBUG`.

## `sources/bpf-next/tools/perf/util/namespaces.c`
- Purpose: tracks namespace metadata from perf namespace records and provides `nsinfo` helpers for mount-namespace switching and PID-namespace awareness.
- Important symbols: `perf_ns__name`, `namespaces__new/free`, `nsinfo__new/copy/get/put`, `nsinfo__init`, `nsinfo__mountns_enter/exit`, `nsinfo__realpath`, `nsinfo__stat`, `nsinfo__is_in_root_namespace`.
- Dependencies/integration: uses `/proc/*/ns/mnt` and `/proc/*/status`, `setns`, RC-check/refcount helpers, and is designed to let symbol/DSO/path resolution happen inside a target process’s mount namespace.
- Risks/study notes: procfs races are expected if target processes exit mid-init; mountns enter/exit must preserve cwd and fd state correctly; PID namespace parsing relies on `Tgid:`/`NStgid:` textual status layout.

## `sources/bpf-next/tools/perf/util/namespaces.h`
- Purpose: public namespace and `nsinfo` declarations.
- Important symbols: `struct namespaces`, RC-declared `struct nsinfo`, `struct nscookie`, `nsinfo__*` APIs, `perf_ns__name`, and `nsinfo__zput`.
- Dependencies/integration: depends on perf record namespace event layout and `internal/rc_check.h`.
- Risks/study notes: `nsinfo` is refcounted through the RC-check wrapper, so direct field access should go through provided accessors/macros.

## `sources/bpf-next/tools/perf/util/off_cpu.h`
- Purpose: declares off-CPU recording integration points and constants.
- Important symbols: `OFFCPU_EVENT`, `OFFCPU_SAMPLE_TYPES`, `OFFCPU_THRESH`, `off_cpu_prepare`, `off_cpu_write`.
- Dependencies/integration: feature-gated on `HAVE_BPF_SKEL`; intended for record/session code to add a BPF-backed off-CPU event stream.
- Risks/study notes: stub implementations return `-1` when BPF skeleton support is absent, so callers must handle unavailable functionality.

## `sources/bpf-next/tools/perf/util/ordered-events.c`
- Purpose: maintains a timestamp-ordered event queue with bounded memory, optional event duplication, and several flushing strategies.
- Important symbols: `ordered_events__queue`, `ordered_events__flush`, `ordered_events__flush_time`, `ordered_events__delete`, `ordered_events__init/free/reinit`, internal `queue_event`, `alloc_event`, `do_flush`.
- Dependencies/integration: coupled to session replay/delivery (`deliver` callback), `session_done()`, progress UI, and perf event payload ownership rules.
- Risks/study notes: insertion is list-based and optimized around temporal locality, not worst-case scale; `copy_on_queue` changes ownership semantics; half-flush logic assumes non-empty queue and timestamp monotonicity is only advisory (`nr_unordered_events` tracks violations).

## `sources/bpf-next/tools/perf/util/ordered-events.h`
- Purpose: declares the ordered-event queue data structures and control APIs.
- Important symbols: `struct ordered_event`, `enum oe_flush`, `ordered_events__deliver_t`, `struct ordered_events_buffer`, `struct ordered_events`, plus inline setters for allocation cap and copy-on-queue.
- Dependencies/integration: queue nodes store original `union perf_event *`, source file path, and file offset for downstream replay/reporting.
- Risks/study notes: consumers must initialize before use and explicitly free/reinit; `max_alloc_size` is a hard cap influencing allocation failure and forced flush behavior.

## `sources/bpf-next/tools/perf/util/parse-branch-options.c`
- Purpose: parses branch sampling filter strings for CLI options.
- Important symbols: `branch_modes[]`, `parse_branch_str`, `parse_branch_stack`.
- Dependencies/integration: maps human-readable tokens to `PERF_SAMPLE_BRANCH_*` bits and is used by parse-options handlers and event-term parsing.
- Risks/study notes: `parse_branch_str` ORs into the caller-provided mode without clearing it; `parse_branch_stack` explicitly rejects double specification (`-b` plus `-j`).

## `sources/bpf-next/tools/perf/util/parse-branch-options.h`
- Purpose: small header exposing branch option parsers.
- Important symbols: `parse_branch_stack`, `parse_branch_str`.
- Dependencies/integration: relies on `struct option` and `__u64` mode storage.
- Risks/study notes: no local validation helpers are exposed; callers are expected to supply initialized mode storage.

## `sources/bpf-next/tools/perf/util/parse-events.c`
- Purpose: the core event-string parser and event-construction pipeline for perf, covering legacy events, PMU events, wildcard PMUs, tracepoints, breakpoints, config terms, modifiers, regrouping, and parser error reporting.
- Important symbols: `__parse_events`, `parse_events_add_pmu`, `parse_events_add_numeric`, `parse_events_add_tracepoint`, `parse_events_add_breakpoint`, `parse_events_multi_pmu_add*`, `parse_events_terms`, `parse_events__modifier_*`, `parse_events_error__*`, `parse_events__sort_events_and_fix_groups`.
- Dependencies/integration: bridges lexer/bison output (`parse-events-flex/bison`) to `evsel`/`evlist`, PMU alias resolution, CPU-map parsing, BPF/address filters, branch option parsing, tracepoint enumeration, and architecture-specific grouping rules (`arch_evlist__cmp`, `arch_evlist__must_be_in_group`, required events).
- Risks/study notes: this file owns much of perf’s CLI/event grammar complexity; term validation is context-sensitive (`config_term_common`, `_pmu`, `_tracepoint`); regrouping can rewrite user-requested groups based on PMU boundaries; several paths intentionally keep partially built evlists on error so callers can clean them up.

## `sources/bpf-next/tools/perf/util/parse-events.h`
- Purpose: public parser API plus grammar-side data structures for parsed terms, errors, modifiers, and parse state.
- Important symbols: `struct parse_events_term`, `struct parse_events_terms`, `struct parse_events_state`, `struct parse_events_modifier`, `struct parse_events_error`, and the large API surface around parsing, term construction/cloning, modifiers, and error reporting.
- Dependencies/integration: shared by CLI parsing, grammar actions, PMU parsing, and test/probe code.
- Risks/study notes: many APIs transfer ownership of heap strings; `parse_events_state` includes testing knobs (`fake_pmu`, `fake_tp`) that materially change validation behavior.

## `sources/bpf-next/tools/perf/util/parse-regs-options.c`
- Purpose: parses user or interrupt register-selection option strings into register masks.
- Important symbols: `parse_user_regs`, `parse_intr_regs`, internal `__parse_regs`, `list_perf_regs`, `name_to_perf_reg_mask`.
- Dependencies/integration: depends on `perf_user_reg_mask`, `perf_intr_reg_mask`, and `perf_reg_name` from the architecture dispatch layer.
- Risks/study notes: supports `?` help output and rejects repeated option use; names are matched case-insensitively but only against the current host arch’s exported register mask.

## `sources/bpf-next/tools/perf/util/parse-regs-options.h`
- Purpose: exposes register-option parsers.
- Important symbols: `parse_user_regs`, `parse_intr_regs`.
- Dependencies/integration: option callbacks for parse-options.
- Risks/study notes: trivial header; correctness depends on arch-specific `perf_regs` backends.

## `sources/bpf-next/tools/perf/util/parse-sublevel-options.c`
- Purpose: parses simple comma-separated `name[=value]` option sublists into integer outputs.
- Important symbols: `perf_parse_sublevel_options`, internal `parse_one_sublevel_option`, `struct sublevel_option` consumer contract.
- Dependencies/integration: generic helper, only depends on debug logging and caller-supplied name/value table.
- Risks/study notes: uses `atoi` with no range/error handling; unknown option names abort the whole parse.

## `sources/bpf-next/tools/perf/util/parse-sublevel-options.h`
- Purpose: declares the simple sublevel option table and parser.
- Important symbols: `struct sublevel_option`, `perf_parse_sublevel_options`.
- Dependencies/integration: caller provides mutable `int *value_ptr` destinations.
- Risks/study notes: API is intentionally minimal and untyped beyond `int`.

## `sources/bpf-next/tools/perf/util/path.c`
- Purpose: path formatting and lightweight file-type helpers.
- Important symbols: `mkpath`, `path__join`, `path__join3`, `is_regular_file`, `is_directory`, `is_directory_at`, and internal `cleanup_path`.
- Dependencies/integration: used by other util code for cache/path assembly and directory probing.
- Risks/study notes: `mkpath` truncation falls back to literal `"/bad-path/"`; `cleanup_path` only strips leading `./` and extra slashes, not general normalization.

## `sources/bpf-next/tools/perf/util/path.h`
- Purpose: declarations for path utilities.
- Important symbols: `path__join`, `path__join3`, `is_regular_file`, `is_directory`, `is_directory_at`.
- Dependencies/integration: forward-declares `struct dirent`.
- Risks/study notes: header omits `mkpath`, so that API is either private or declared elsewhere.

## `sources/bpf-next/tools/perf/util/perf-hooks-list.h`
- Purpose: X-macro list of supported hook names.
- Important symbols: `record_start`, `record_end`, `test`.
- Dependencies/integration: included multiple times by `perf-hooks.c` and `perf-hooks.h` to generate descriptors and inline invokers.
- Risks/study notes: adding/removing hooks here changes both ABI-like symbol exposure and runtime hook registry contents.

## `sources/bpf-next/tools/perf/util/perf-hooks.c`
- Purpose: runtime hook registry and safe-ish invocation wrapper for optional perf hooks.
- Important symbols: `perf_hooks__invoke`, `perf_hooks__recover`, `perf_hooks__set_hook`, `perf_hooks__get_hook`, generated `__perf_hook_desc_*` and `__perf_hook_func_*`.
- Dependencies/integration: uses `sigsetjmp/siglongjmp` to recover from hook-triggered faults and nulls out a crashing hook function after a SIGSEGV recovery path calls `perf_hooks__recover`.
- Risks/study notes: recovery relies on external signal-handler cooperation and a single global `current_perf_hook`; hook invocation is process-global and not thread-isolated.

## `sources/bpf-next/tools/perf/util/perf-hooks.h`
- Purpose: public hook API and generated per-hook inline invokers.
- Important symbols: `perf_hook_func_t`, `struct perf_hook_desc`, `perf_hooks__invoke`, `perf_hooks__recover`, `perf_hooks__set_hook`, `perf_hooks__get_hook`, and generated `perf_hooks__invoke_<name>()`.
- Dependencies/integration: consumes `perf-hooks-list.h` via X-macro expansion.
- Risks/study notes: hook names are string-keyed at runtime; headers expose generated global descriptors, so hook set is compile-time fixed.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_aarch64.c`
- Purpose: AArch64 register-name/mask backend plus SDT operand normalization.
- Important symbols: `__perf_sdt_arg_parse_op_arm64`, `__perf_reg_mask_arm64`, `__perf_reg_name_arm64`, `__perf_reg_ip_arm64`, `__perf_reg_sp_arm64`.
- Dependencies/integration: regex parsing for SDT operands, `getauxval(HWCAP_SVE)` for optional `VG`, and `sys_perf_event_open` probing to verify extended-register sampling support.
- Risks/study notes: regexes are lazily compiled into static globals; the SVE `VG` bit is only exposed if both HWCAP and perf-event open support align.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_arm.c`
- Purpose: ARM register backend with static full-mask support.
- Important symbols: `__perf_reg_mask_arm`, `__perf_reg_name_arm`, `__perf_reg_ip_arm`, `__perf_reg_sp_arm`.
- Dependencies/integration: maps perf ARM register enums from arch headers to human-readable names.
- Risks/study notes: no runtime probing; assumes `PERF_REGS_MASK` is valid for both user and interrupt cases.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_csky.c`
- Purpose: C-SKY register backend with ABI-sensitive naming.
- Important symbols: `__perf_reg_mask_csky`, `__perf_reg_name_csky`, `__perf_reg_ip_csky`, `__perf_reg_sp_csky`.
- Dependencies/integration: includes C-SKY arch register enums and checks ELF `e_flags` to suppress V2-incompatible extended registers.
- Risks/study notes: behavior depends on ELF ABI flags, unlike most backends; invalid `e_flags` handling would mislabel or overexpose registers.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_loongarch.c`
- Purpose: LoongArch register backend.
- Important symbols: `__perf_reg_mask_loongarch`, `__perf_reg_name_loongarch`, `__perf_reg_ip_loongarch`, `__perf_reg_sp_loongarch`.
- Dependencies/integration: pure enum-to-name mapping from LoongArch perf register definitions.
- Risks/study notes: names use mixed formatting (`PC`, `%rN`), so consumers should not assume a uniform style across architectures.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_mips.c`
- Purpose: MIPS register backend.
- Important symbols: `__perf_reg_mask_mips`, `__perf_reg_name_mips`, `__perf_reg_ip_mips`, `__perf_reg_sp_mips`.
- Dependencies/integration: direct mapping from MIPS perf register enums.
- Risks/study notes: exposes only a subset of MIPS GPRs present in the enum list; unknown IDs return `NULL` for higher-level fallback logging.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_powerpc.c`
- Purpose: PowerPC register backend, SDT operand rewriting, and interrupt extended-register probing for PMU-specific registers.
- Important symbols: `__perf_sdt_arg_parse_op_powerpc`, `__perf_reg_mask_powerpc`, `__perf_reg_name_powerpc`, `__perf_reg_ip_powerpc`, `__perf_reg_sp_powerpc`.
- Dependencies/integration: regex-based SDT parsing, POWER PVR inspection via `mfspr`, platform-specific PMU masks, and runtime `perf_event_open` probing for interrupt register sampling.
- Risks/study notes: conditional compilation around `__powerpc64__ && __powerpc__` changes mask behavior; supported PVR values are hardcoded to POWER9/10/11 paths.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_riscv.c`
- Purpose: RISC-V register backend.
- Important symbols: `__perf_reg_mask_riscv`, `__perf_reg_name_riscv`, `__perf_reg_ip_riscv`, `__perf_reg_sp_riscv`.
- Dependencies/integration: static enum-to-name mapping.
- Risks/study notes: simple backend; unknown IDs are delegated upward to generic debug/fallback handling.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_s390.c`
- Purpose: s390 register backend and SDT operand parsing.
- Important symbols: `__perf_reg_mask_s390`, `__perf_reg_name_s390`, `__perf_reg_ip_s390`, `__perf_reg_sp_s390`, `__perf_sdt_arg_parse_op_s390`.
- Dependencies/integration: regex-based acceptance of `%rN` or displacement forms, with returned operand strings already suitable for uprobe use.
- Risks/study notes: regex initialization tracks partial progress with an `initialized` integer; operand support is intentionally narrow and skips many SDT forms.

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_x86.c`
- Purpose: x86/x86_64 register backend, SDT operand rewriting, and extended-register sampling detection.
- Important symbols: `__perf_sdt_arg_parse_op_x86`, `__perf_reg_mask_x86`, `__perf_reg_name_x86`, `__perf_reg_ip_x86`, `__perf_reg_sp_x86`, plus the `sdt_reg_tbl` renaming table.
- Dependencies/integration: regex parsing rewrites gas register names into uprobe-accepted names; hybrid/core PMU count affects extended-mask probing; runtime `perf_event_open` decides whether XMM regs can be sampled on interrupts.
- Risks/study notes: unsupported scaled/indexed/immediate operands are silently skipped; x86 register renaming is table-driven and incomplete by design for unsupported forms.

## `sources/bpf-next/tools/perf/util/perf_api_probe.c`
- Purpose: probes kernel/perf API feature support by opening small test events with specific attr bits set.
- Important symbols: `perf_can_sample_identifier`, `perf_can_comm_exec`, `perf_can_record_switch_events`, `perf_can_record_text_poke_events`, `perf_can_record_build_id`, `perf_can_record_cgroup`, `perf_can_record_cpu_wide`, `perf_can_aux_sample`, and helpers `perf_do_probe_api`, `perf_probe_api`.
- Dependencies/integration: uses event parsing to synthesize probe evsels, `sys_perf_event_open`, online CPU discovery, and PMU scanning fallback from software events to core PMU events.
- Risks/study notes: static `pid` fallback from `-1` to `0` caches an access-mode decision globally; probing infers support from syscall behavior and errno conventions, so kernel ABI quirks matter.

## `sources/bpf-next/tools/perf/util/perf_api_probe.h`
- Purpose: declares perf API feature probes.
- Important symbols: `perf_can_aux_sample`, `perf_can_comm_exec`, `perf_can_record_cpu_wide`, `perf_can_record_switch_events`, `perf_can_record_text_poke_events`, `perf_can_sample_identifier`, `perf_can_record_build_id`, `perf_can_record_cgroup`.
- Dependencies/integration: used by higher-level record/report code to gate optional features.
- Risks/study notes: API exposes only booleans, so callers cannot distinguish “unsupported” from “probe failed for environment reasons”.

## `sources/bpf-next/tools/perf/util/perf_event_attr_fprintf.c`
- Purpose: pretty-printer for `struct perf_event_attr`, including symbolic decoding of type/config/sample/read-format bitfields.
- Important symbols: `perf_event_attr__fprintf`, helpers `__p_sample_type`, `__p_branch_sample_type`, `__p_read_format`, `__p_type_id`, `__p_config_id`, and the stringify helpers for hardware/software/cache ids.
- Dependencies/integration: uses PMU lookup to print raw events with PMU context and tracepoint name resolution via `tracepoint_id_to_name`.
- Risks/study notes: output quality depends on PMU discovery and extended-type decoding; unknown values fall back to raw numeric/hex output, which is correct but less readable.

## `sources/bpf-next/tools/perf/util/perf_regs.c`
- Purpose: central architecture-dispatch layer for register masks, register names, IP/SP canonical registers, SDT operand parsing, and cached register value extraction.
- Important symbols: `perf_sdt_arg_parse_op`, `perf_intr_reg_mask`, `perf_user_reg_mask`, `perf_reg_name`, `perf_reg_value`, `perf_arch_reg_ip`, `perf_arch_reg_sp`.
- Dependencies/integration: routes on ELF `e_machine` to the arch backend files; `perf_reg_value` works against `struct regs_dump` cache state from sampled register payloads.
- Risks/study notes: unsupported architectures log and fall back to empty/zero/`"unknown"` results; `perf_reg_value` assumes `regs->mask` ordering matches the packed `regs` array.

## `sources/bpf-next/tools/perf/util/perf_regs.h`
- Purpose: public register/SDT dispatch API and backend declarations.
- Important symbols: `SDT_ARG_VALID`, `SDT_ARG_SKIP`, dispatch APIs, per-arch backend prototypes, and `DWARF_MINIMAL_REGS`.
- Dependencies/integration: shared by register CLI parsing, sample decoding, SDT probe handling, and arch backends.
- Risks/study notes: header is effectively an ABI contract between generic code and arch-specific implementations; missing backend support degrades at runtime, not compile time.

## `sources/bpf-next/tools/perf/util/pfm.c`
- Purpose: optional libpfm4 integration for parsing libpfm event strings and listing supported libpfm events as perf events.
- Important symbols: `parse_libpfm_events_option`, `print_libpfm_events`, `is_libpfm_event_supported`, `print_libpfm_event`, `libpfm_initialize`.
- Dependencies/integration: depends on libpfm’s encoding and enumeration APIs, then reuses perf’s `evsel`/`evlist` machinery to add/open events and print them through `print_callbacks`.
- Risks/study notes: support is determined by actual event open on the host, not just libpfm metadata; group parsing is simple and rejects nested groups; init failures only warn.

## `sources/bpf-next/tools/perf/util/pfm.h`
- Purpose: public libpfm integration interface with compile-time stubs.
- Important symbols: `parse_libpfm_events_option`, `print_libpfm_events`.
- Dependencies/integration: feature-gated on `HAVE_LIBPFM`; without it, parsing becomes a no-op success and listing prints nothing.
- Risks/study notes: stubbed success for `parse_libpfm_events_option` can hide missing libpfm support unless callers separately gate UX/messages.
