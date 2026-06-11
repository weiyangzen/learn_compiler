## `sources/bcc/libbpf-tools/map_helpers.c`
- **Purpose:** Implements `dump_hash()` for userspace libbpf tools to bulk-read hash map keys/values, optionally deleting entries as they are consumed.
- **Important symbols/configuration:** `batch_map_ops` is a process-global capability cache; `dump_hash_batch()` uses `bpf_map_lookup_batch()` / `bpf_map_lookup_and_delete_batch()`, while `dump_hash_iter()` falls back to `bpf_map_get_next_key()` plus per-key lookup/delete. Input validation rejects null buffers and zero key/value sizes.
- **Dependencies/integration/risks:** Depends on `<bpf/bpf.h>` APIs via the header. It is a shared helper for tools that want map draining without embedding kernel-version checks. Risk areas are pointer arithmetic on `void *` (GNU C extension), the global `batch_map_ops` affecting all future calls after one `EINVAL`, and reliance on caller-provided `invalid_key` for iterative traversal correctness.

## `sources/bcc/libbpf-tools/map_helpers.h`
- **Purpose:** Declares the shared userspace helper `dump_hash()` for libbpf-based tools.
- **Important symbols/configuration:** The API requires caller-managed buffers for keys/values, explicit element sizes, a mutable `count`, an `invalid_key` sentinel for fallback iteration, and a `lookup_and_delete` mode switch.
- **Dependencies/integration/risks:** Includes `<bpf/bpf.h>` for `__u32` and map syscall declarations. Header is intentionally narrow; the main usage constraint is that callers must size buffers exactly and provide a valid sentinel key when non-batch traversal is needed.

## `sources/bcc/libbpf-tools/maps.bpf.h`
- **Purpose:** Provides an eBPF-side helper `bpf_map_lookup_or_try_init()` to emulate “lookup or initialize” behavior for maps.
- **Important symbols/configuration:** The helper first looks up `key`, then attempts `bpf_map_update_elem(..., BPF_NOEXIST)`, tolerates `-EEXIST`, and finally re-looks up. The comment explains why `err` is stored as `int` instead of `long` to avoid sign-extension bugs on some inlined helper-return paths.
- **Dependencies/integration/risks:** Depends on `bpf_helpers.h` and `asm-generic/errno.h`. It is used by BPF programs such as `memleak.bpf.c` to safely initialize aggregation entries. Main study point is the verifier-safe, race-tolerant pattern; risk is only eventual failure returning `0`, so callers must treat null as both allocation/init failure and real absence.

## `sources/bcc/libbpf-tools/mdflush.bpf.c`
- **Purpose:** eBPF producer for `mdflush`, tracing `md_flush_request` and emitting one event per flush request.
- **Important symbols/configuration:** Defines `events` as a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`; exports both `fentry/md_flush_request` and `kprobe/md_flush_request` variants for kernel capability fallback; each handler fills `struct event` with `pid`, `comm`, and disk name via `get_gendisk(bio)` and `BPF_CORE_READ_STR_INTO`.
- **Dependencies/integration/risks:** Depends on CO-RE headers, `core_fixes.bpf.h`, and ABI in `mdflush.h`. Integration is simple: user space disables one probe flavor, attaches the other, and reads perf events. Risk is duplicated logic across the two probe bodies and dependence on `get_gendisk()` from the unseen compatibility layer.

## `sources/bcc/libbpf-tools/mdflush.c`
- **Purpose:** CLI frontend for the md flush tracer; loads the skeleton, selects probe type, polls events, and prints a live table.
- **Important symbols/configuration:** `-v` controls libbpf debug logging; `fentry_can_attach("md_flush_request", NULL)` decides whether to disable the kprobe or fentry program; perf buffering uses `PERF_BUFFER_PAGES=16` and `PERF_POLL_TIMEOUT_MS=100`.
- **Dependencies/integration/risks:** Depends on `mdflush.skel.h`, `trace_helpers.h`, perf-buffer APIs, and the shared `struct event` layout. Integration role is standard libbpf tool orchestration. Risk notes: the error message after `perf_buffer__new()` prints `err` even though that call does not set it, and output is lossy under sustained load because dropped events are only reported, not recovered.

## `sources/bcc/libbpf-tools/mdflush.h`
- **Purpose:** Shared event ABI between the BPF program and userspace printer for `mdflush`.
- **Important symbols/configuration:** Defines `TASK_COMM_LEN`, `DISK_NAME_LEN`, and `struct event { __u32 pid; char comm[16]; char disk[32]; }`.
- **Dependencies/integration/risks:** This file is the contract both sides must compile against. Small fixed-width string buffers keep event size simple, but truncation of long disk names or command names is expected.

## `sources/bcc/libbpf-tools/memleak.bpf.c`
- **Purpose:** Core eBPF logic for tracking outstanding allocations in either userspace allocators or kernel allocation tracepoints.
- **Important symbols/configuration:** Read-only tunables include `min_size`, `max_size`, `page_size`, `sample_rate`, `trace_all`, `stack_flags`, `wa_missing_free`, and `combined_only`. Maps include per-thread temporary state (`sizes`, `memptrs`), outstanding allocations by address (`allocs`), aggregate stats by stack (`combined_allocs`), and `stack_traces`. Helper flow centers on `gen_alloc_enter()`, `gen_alloc_exit2()`, and `gen_free_enter()`.
- **Dependencies/integration/risks:** Depends on `maps.bpf.h`, `memleak.h`, and kernel-version abstraction helpers from `core_fixes.bpf.h`. It integrates with many uprobes and tracepoints attached from user space. Risks include sampling bias via `ktime % sample_rate`, possible multiplication overflow in `calloc_enter`, ambiguity between page PFNs and virtual addresses in mixed kernel modes, and aggregation packing limits in `combined_alloc_info` (`40` bits size, `24` bits count).

## `sources/bcc/libbpf-tools/memleak.c`
- **Purpose:** Full-featured userspace controller for `memleak`, handling CLI parsing, child-process orchestration, BPF configuration, symbolization, and periodic reporting.
- **Important symbols/configuration:** Large `env` controls kernel vs userspace tracing, min/max sizes, age pruning, sampling, stack limits, allocator object/symbol prefix, and combined-vs-detailed reporting. `fork_sync_exec()` plus `eventfd` coordinates tracing a spawned command before `exec()`. `attach_uprobes()` wires the allocator symbol set, with relaxed failure rules for optional/deprecated allocators.
- **Dependencies/integration/risks:** Depends on `memleak.skel.h`, `trace_helpers.h`, optional `blazesym`, and libbpf map mutation APIs. Integration role is substantial: it writes rodata, resizes stack maps, disables incompatible tracepoints, aggregates BPF map contents into sortable `struct allocation` arrays, and prints symbolized stacks. Risks/study notes: `env.command`, `env.object`, and prefixes are fixed small buffers that can truncate inputs; allocation grouping in `print_outstanding_allocs()` is `O(n^2)` in distinct-stack count; attached-probe naming has a likely typo in the jemalloc path (`mremap` attaches using `mmap_enter/mmap_exit`); and `execl(command, command, NULL)` executes only absolute/path-valid binaries with no shell parsing.

## `sources/bcc/libbpf-tools/memleak.h`
- **Purpose:** Shared constants and compact data structures for the memleak toolchain.
- **Important symbols/configuration:** `ALLOCS_MAX_ENTRIES`, `COMBINED_ALLOCS_MAX_ENTRIES`, `MAP_FAILED`, `struct alloc_info`, and `union combined_alloc_info` with packed `total_size`/`number_of_allocs` bitfields.
- **Dependencies/integration/risks:** The header defines both BPF map value ABI and userspace interpretation. The packed union is space-efficient for atomic add/sub on a single `__u64`, but it caps aggregate size/count and deserves attention when studying overflow behavior.

## `sources/bcc/libbpf-tools/mountsnoop.bpf.c`
- **Purpose:** eBPF tracepoint collector for mount-related syscalls, pairing syscall entry arguments with exit results and emitting a normalized event.
- **Important symbols/configuration:** Uses `args` hash map keyed by TID to store `struct arg` between entry and exit. `probe_entry()` filters by `target_pid`, timestamps the call, and copies syscall-specific arguments from `union sys_arg`. `probe_exit()` allocates an `event`, computes latency, records mount namespace ID, copies user strings, and submits the record.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h` buffer helpers and ABI from `mountsnoop.h`. Integration is entry/exit correlation for six syscall families. Risks are high event size due to multiple `PATH_MAX` buffers, possible truncation of long user strings, and loss of in-flight state if `reserve_buf()` fails before cleanup.

## `sources/bcc/libbpf-tools/mountsnoop.c`
- **Purpose:** User-facing decoder/printer for mount syscall tracing, including both compact and vertical output formats.
- **Important symbols/configuration:** CLI toggles PID filter, timestamp emission, detailed mode, and verbosity. Several static tables decode mount, `fsmount`, `fsconfig`, and `move_mount` flags. `gen_call()` renders a syscall-like string from `struct event`; `main()` conditionally disables newer syscall tracepoints if the running kernel lacks them.
- **Dependencies/integration/risks:** Depends on `mountsnoop.skel.h`, `compat.h`, `btf_helpers.h`, and `trace_helpers.h`. It uses the repo’s `bpf_buffer` abstraction rather than raw perf/ring APIs. Risks/study notes: some formatting helpers use static buffers and are not reentrant; `gen_call()`’s `MOVE_MOUNT` format appears mismatched with the syscall signature and the event schema does not store `flags` for `move_mount` in BPF before printing it, so displayed flags may be bogus or uninitialized.

## `sources/bcc/libbpf-tools/mountsnoop.h`
- **Purpose:** Shared schema for mount syscall argument capture and emitted events.
- **Important symbols/configuration:** Defines `enum op`, `union sys_arg`, per-thread `struct arg`, and large `struct event` with per-operation unions for `mount`, `umount`, `fsopen`, `fsconfig`, `fsmount`, and `move_mount`.
- **Dependencies/integration/risks:** This header is the ABI between BPF and user space. Large fixed arrays (`PATH_MAX`, `DATA_LEN`) simplify decoding but make each event heavy; any field omission here directly constrains what the printer can show.

## `sources/bcc/libbpf-tools/numamove.bpf.c`
- **Purpose:** Minimal eBPF counter for measuring count and latency of NUMA misplaced page/folio migrations.
- **Important symbols/configuration:** Uses `start` hash keyed by PID/TID low bits to store start timestamps. Global BSS scalars `latency` and `num` are atomically incremented on exit. Four entry probes and four exit probes support both `page` and newer `folio` APIs plus fentry/kprobe fallback.
- **Dependencies/integration/risks:** Integration is intentionally simple so user space can read counters by memory-mapped BSS. Risk points are coarse attribution by 32-bit ID, millisecond truncation in `delta / 1000000U`, and no per-CPU separation, so this is a summary counter rather than a precise histogram.

## `sources/bcc/libbpf-tools/numamove.c`
- **Purpose:** Userspace reporter for NUMA migration count and total latency per second.
- **Important symbols/configuration:** Selects among `migrate_misplaced_folio`/`page` and fentry/kprobe variants based on runtime capability; requires BPF BSS mmap support (`obj->bss`). The main loop prints and resets `obj->bss->num` and `obj->bss->latency` once per second via `__atomic_exchange_n`.
- **Dependencies/integration/risks:** Depends on `numamove.skel.h` and `trace_helpers.h`. It mostly acts as capability selection plus formatted polling. Risks are limited: output is aggregate-only, signal handling is SIGINT-only, and there is a typo in an error message (“skelect”), but behavior is straightforward.

## `sources/bcc/libbpf-tools/offcputime.bpf.c`
- **Purpose:** eBPF engine for attributing off-CPU time to kernel/user stack traces on `sched_switch`.
- **Important symbols/configuration:** Ro-data filters include kernel-only/user-only flags, block-time range, PID/TGID filters, and task-state filter. `start` stores `internal_key { start_ts, key_t }` by PID, `stackmap` stores stacks, `info` aggregates `val_t.delta` by `key_t`, and `tgids`/`pids` maps encode allow-lists. `handle_sched_switch()` records stacks on `prev` switch-out and charges elapsed time to `next` when it runs again.
- **Dependencies/integration/risks:** Depends on `offcputime.h` and `core_fixes.bpf.h`. It supports `tp_btf/sched_switch` and `raw_tp/sched_switch`. Risks/study notes: map keying by PID with special handling for idle task IDs is subtle; stack capture failures are preserved as negative IDs for user-space reporting; and `allow_record()` is applied only to `prev`, so accounting semantics follow “record a block when a monitored task is switched out, finish it when that same task returns.”

## `sources/bcc/libbpf-tools/offcputime.c`
- **Purpose:** CLI and summarizer for off-CPU stack aggregation, with PID/TID filtering and symbolized kernel/user stacks.
- **Important symbols/configuration:** Parses comma-separated PID/TID lists into fixed arrays, controls stack depth/storage sizes, block-time bounds, and optional task-state filtering. It configures BPF rodata and map sizes, selects `tp_btf` vs raw tracepoint, preloads filter maps, sleeps for the requested duration, then walks `info` and `stackmap` to print stacks and cumulative microseconds.
- **Dependencies/integration/risks:** Depends on `offcputime.skel.h`, `trace_helpers.h`, `ksyms`, and `syms_cache`. Integration role is post-processing only after capture completes. Risks include memory leaks from `strdup(arg)` in parsing, empty `sig_handler()` used only to interrupt sleep, no sort of output by hottest stack, and partial stack reporting when symbol caches fail.

## `sources/bcc/libbpf-tools/offcputime.h`
- **Purpose:** Shared key/value schema for off-CPU aggregation maps.
- **Important symbols/configuration:** `struct key_t` combines kernel PID/TGID plus user/kernel stack IDs; `struct val_t` holds accumulated `delta` and task `comm`. `MAX_PID_NR` and `MAX_TID_NR` cap user-provided filter list sizes.
- **Dependencies/integration/risks:** The header defines how BPF aggregation keys are interpreted in user space. Fixed filter array sizes are a user-visible scalability limit.

## `sources/bcc/libbpf-tools/oomkill.bpf.c`
- **Purpose:** Small kprobe-based eBPF producer for OOM kill events.
- **Important symbols/configuration:** Hooks `oom_kill_process`, allocates `struct data_t` from the shared buffer helper, records triggering PID/comm, chosen victim TGID/comm, and `totalpages`, then submits the event.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h` buffer helpers and ABI from `oomkill.h`. Integration is direct and simple. Risks are kernel-structure dependence on `struct oom_control` fields and lack of any fallback attachment strategy beyond the single kprobe.

## `sources/bcc/libbpf-tools/oomkill.c`
- **Purpose:** User-space frontend for live OOM kill tracing.
- **Important symbols/configuration:** Uses `ensure_core_btf()` before opening the skeleton, creates the repo’s `bpf_buffer`, and prints timestamped messages including load average when available via `str_loadavg()`. `-v` only controls libbpf debug output.
- **Dependencies/integration/risks:** Depends on `oomkill.skel.h`, `compat.h`, `btf_helpers.h`, and `trace_helpers.h`. Integration is standard open/load/attach/poll. Risks are minimal; main limitation is one-line reporting only, with no structured aggregation or backpressure handling beyond lost-event notices.

## `sources/bcc/libbpf-tools/oomkill.h`
- **Purpose:** Shared event ABI for OOM kill tracing.
- **Important symbols/configuration:** `struct data_t` carries triggering PID, victim PID, victim page count, and fixed-size command names.
- **Dependencies/integration/risks:** Tight, stable schema for BPF-to-user transfer. Fixed `TASK_COMM_LEN` truncation applies to both comm fields.

## `sources/bcc/libbpf-tools/opensnoop.bpf.c`
- **Purpose:** eBPF tracer for `open`, `openat`, and `openat2`, with filters and optional full-path enrichment.
- **Important symbols/configuration:** Ro-data filters include target pid/tgid/uid, failed-only mode, and `full_path`. `start` stores per-thread `args_t` from syscall entry. `trace_exit()` builds an `event`, copies the filename, infers `mode` relevance from open flags, captures two user return addresses via `bpf_get_stack()`, and optionally appends cwd path segments using `bpf_getcwd()`.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h`, `opensnoop.h`, and `path_helpers.bpf.h`. Integration role is event production for a rich userspace printer. Risks include partial/relative path reconstruction rather than canonical absolute paths, user-stack capture limited to two callers, and reliance on static buffer layout in `struct full_path`.

## `sources/bcc/libbpf-tools/opensnoop.c`
- **Purpose:** Userspace decoder for open-family syscall events with filtering, optional duration, extended fields, name substring filtering, and optional caller symbolization.
- **Important symbols/configuration:** `env` maps CLI flags to rodata filters and output controls. `handle_event()` copies perf/ring data into a stack-local `struct event` for alignment safety, does user-space comm substring filtering, decodes fd/error, and optionally uses blazesym on the two captured caller addresses. `main()` also disables unsupported `open`/`openat2` tracepoints per architecture/kernel.
- **Dependencies/integration/risks:** Depends on `opensnoop.skel.h`, repo buffer/BTF helpers, `path_helpers.h`, and optional `blazesym`. Integration is standard libbpf skeleton orchestration with printing. Risks/study notes: there is duplicated filtering split across kernel and user space (`name` only in user space); `struct event` contains an unused `ts`; and full-path rendering depends on best-effort cwd snapshots, not kernel-resolved final paths after lookup.

## `sources/bcc/libbpf-tools/opensnoop.h`
- **Purpose:** Shared schema for open syscall argument staging and emitted events.
- **Important symbols/configuration:** Defines `INVALID_UID`, `struct args_t` for entry-time syscall args, and `struct event` containing pid, uid, return code, flags, mode, two caller slots, `comm`, and embedded `struct full_path`.
- **Dependencies/integration/risks:** Depends on `path_helpers.h` for the packed path representation. ABI is richer than older opensnoop variants because it reserves space for caller addresses and reconstructed paths; event size is correspondingly larger.

## `sources/bcc/libbpf-tools/path_helpers.bpf.h`
- **Purpose:** eBPF-side helpers for serializing a dentry/mount path chain into the project’s `full_path` buffer format.
- **Important symbols/configuration:** `bpf_dentry_full_path()` walks upward through dentries and across mount parents, writing one path component per `NAME_MAX` slot and incrementing `path_depth`; `bpf_getcwd()` seeds that walk from `current->fs->pwd`.
- **Dependencies/integration/risks:** Depends on CO-RE access to `task_struct`, `dentry`, and mount internals plus the shared format in `path_helpers.h`. It integrates with `opensnoop.bpf.c` when `full_path` is requested. Risks are bounded depth (`MAX_PATH_DEPTH`), silent truncation when components exceed `name_len`, and dependence on mount internals (`struct mount`) that are more brittle than higher-level helpers.

## `sources/bcc/libbpf-tools/path_helpers.c`
- **Purpose:** Userspace renderer for the serialized `struct full_path` produced by the BPF helpers.
- **Important symbols/configuration:** `print_full_path()` walks `path->depth` downward, prints each stored component, suppresses duplicate root `/`, and omits a leading slash for truncated/failed top-level segments.
- **Dependencies/integration/risks:** Depends only on `path_helpers.h` and stdio. Integration is currently with `opensnoop.c`. Main study note is that the on-wire path format is reverse-component storage, not a flat string; risk is output ambiguity when capture failed or max depth was reached.

## `sources/bcc/libbpf-tools/path_helpers.h`
- **Purpose:** Shared path serialization ABI used by BPF and userspace path helpers.
- **Important symbols/configuration:** Defines `NAME_MAX`, `MAX_PATH_DEPTH`, and `struct full_path { char pathes[NAME_MAX * MAX_PATH_DEPTH]; unsigned int depth; int failed; }`.
- **Dependencies/integration/risks:** This header fixes the memory layout for path reconstruction across kernel/user boundaries. The model is intentionally simple but space-heavy and limited to a bounded number of path components.
