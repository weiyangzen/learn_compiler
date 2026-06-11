## `sources/bcc/libbpf-tools/profile.bpf.c`

Purpose: eBPF sampler attached to a perf event. On each sample it captures current PID/TID, command name, optional kernel/user stack IDs, and increments an aggregated count keyed by `(pid, user_stack_id, kern_stack_id, comm)`.

Important symbols/configuration:
- `const volatile` rodata flags: `kernel_stacks_only`, `user_stacks_only`, `include_idle`, `filter_by_pid`, `filter_by_tid`, `use_pidns`, `pidns_dev`, `pidns_ino`. These are configured from user space before load.
- Maps:
  - `stackmap`: `BPF_MAP_TYPE_STACK_TRACE`, stack storage for `bpf_get_stackid()`.
  - `counts`: hash from `struct key_t` to `u64`, bounded by `MAX_ENTRIES`.
  - `pids`, `tids`: filter sets keyed by `u32`.
- `do_perf_event()`: main sampling handler.

Dependencies:
- Shared ABI from [`profile.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.h).
- Generic BPF map declarations from `maps.bpf.h`.
- Kernel helpers: `bpf_get_current_pid_tgid`, `bpf_get_ns_current_pid_tgid`, `bpf_get_current_comm`, `bpf_get_stackid`, `bpf_map_lookup_or_try_init`.

Integration role:
- Receives periodic triggers from perf events opened by user space in `profile.c`.
- Produces aggregated stack IDs and counts for postprocessing/symbolization in user space.

Risks:
- `bpf_get_stackid()` can fail for expected reasons (`-EFAULT`) or collision/storage pressure (`-EEXIST`); user space must interpret these carefully.
- PID namespace translation is conditional; fallback is host PID/TID.
- `include_idle` check relies on `tid == 0`, so idle filtering is intentionally coarse.
- Sampling aggregation key includes `comm`, so identical stacks from renamed tasks split counts.

Study notes:
- The code deliberately records stack IDs, not raw stacks, to minimize per-sample cost.
- User/kernel stack disabling is encoded by storing `-1` in the corresponding stack ID field.

## `sources/bcc/libbpf-tools/profile.c`

Purpose: CLI/front-end for the `profile` tool. It parses options, configures and loads the BPF object, opens per-CPU perf sampling events, resolves stack symbols, and prints aggregated results in multiline or folded format.

Important symbols/configuration:
- `env`: runtime settings including PID/TID filters, stack mode flags, `stack_storage_size`, `perf_max_stack_depth`, `duration`, `sample_freq`, `cpu`, `folded`, `delimiter`.
- CLI parsing in `parse_arg()` handles `-p`, `-L`, `-U`, `-K`, `-F`, `-d`, `-I`, `-C`, `-f`, plus custom option IDs for stack depth/storage size.
- Formatting support:
  - `struct fmt_t`
  - `stacktrace_formats[]`
  - `print_stacktrace`, `print_user_stacktrace`, `print_kern_stacktrace`, `print_count`.
- Collection/ordering:
  - `read_counts_map()`
  - `cmp_counts()`
  - `print_counts()`.

Dependencies:
- Generated skeleton `profile.skel.h`.
- Shared ABI/constants from [`profile.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.h).
- `trace_helpers.h` utilities: visible call sites include `split_convert`, `str_to_int`, `probe_bpf_ns_current_pid_tgid`, `ksyms__load`, `syms_cache__new`, symbol lookup helpers.
- libbpf APIs for object loading, map sizing, map updates, program attach, link lifetime.

Integration role:
- Writes rodata flags consumed by `profile.bpf.c`.
- Resizes `stackmap` based on CLI depth/storage settings before load.
- Populates `pids`/`tids` filter maps when requested.
- Attaches `do_perf_event` to one perf event per CPU (or one selected CPU).
- Converts stack IDs in `counts` into human-readable symbol stacks using kernel and per-PID user symbol caches.

Risks:
- `cmp_counts()` returns `y - x` as `int`; large `u64` deltas can overflow comparator semantics.
- `read_counts_map()` assumes the caller allocated `MAX_ENTRIES`; if the map is saturated, iteration truncation is not explicitly guarded.
- `sleep(env.duration)` is used even when `duration == INT_MAX`; signal interruption is the intended exit path.
- `has_collision` in `print_counts()` is overwritten, not accumulated, so warning text may miss earlier collisions.
- Perf attach failure on one CPU aborts the whole setup after partial attachment.
- PID and TID filters are mutually exclusive in practice because only one rodata flag path is set.

Study notes:
- The folded output prints user stack before kernel stack; multiline prints kernel then user.
- Namespace-aware PID translation is opportunistic: `set_pidns()` enables it only if helper support and `/proc/self/ns/pid` stat both succeed.
- Stack display warnings distinguish expected missing stacks from map collision pressure.

## `sources/bcc/libbpf-tools/profile.h`

Purpose: shared ABI/header for both BPF and user-space sides of `profile`.

Important symbols/configuration:
- Limits: `MAX_CPU_NR`, `MAX_ENTRIES`, `MAX_PID_NR`, `MAX_TID_NR`, `TASK_COMM_LEN`.
- `struct key_t`: aggregation key containing `pid`, `user_stack_id`, `kern_stack_id`, and `name`.

Dependencies:
- Used directly by both [`profile.bpf.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.bpf.c) and [`profile.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/profile.c).

Integration role:
- Defines the exact key layout for the `counts` hash map and therefore the user/kernel ABI for aggregation results.

Risks:
- Hardcoded maxima constrain runtime scalability; exceeding CPU/PID/TID capacities requires recompilation.
- `name` in the key increases cardinality; same process/stacks under different `comm` values become separate buckets.

Study notes:
- This header is small but critical: any layout drift would break map key interpretation between BPF and user space.

## `sources/bcc/libbpf-tools/readahead.bpf.c`

Purpose: eBPF instrumentation for filesystem read-ahead effectiveness. It tracks when read-ahead-driven page allocations happen, when those pages are later accessed, and records latency-to-use into a histogram plus unused/total counters.

Important symbols/configuration:
- Maps:
  - `in_readahead`: per-PID marker that current execution is inside read-ahead.
  - `birth`: maps `struct page *` to allocation timestamp.
- Global `struct hist hist = {}` in BSS for mmap-readable summary output.
- Probe flow:
  - `do_page_cache_ra`: mark current PID as inside read-ahead.
  - `alloc_done()`: on allocation return, if PID is in read-ahead, timestamp the page and increment `hist.unused`/`hist.total`.
  - `do_page_cache_ra_ret`: clear per-PID read-ahead marker.
  - `mark_accessed()`: if page has a birth timestamp, compute age bucket via `log2l(delta / 1000000U)`, increment histogram, decrement `unused`, delete birth entry.
  - Access hooks exist for both `folio` and `page` APIs.

Dependencies:
- Shared histogram definition from [`readahead.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.h).
- `bits.bpf.h` provides `log2l`.
- Kernel fentry/fexit attachment support and page/folio types from `vmlinux.h`.

Integration role:
- Supplies live counters in BSS and uses hash maps for in-kernel correlation between allocation and later access.
- User space only needs to attach the right kernel symbols and then read `obj->bss->hist`.

Risks:
- `in_readahead` is keyed only by PID (`u32` low half of `bpf_get_current_pid_tgid()`), so it is effectively TID-scoped only because the low 32 bits are returned; this subtlety matters for concurrency interpretation.
- `alloc_done()` does not check for null `ret`/`page`; it assumes hooked allocation-return sites provide valid pages.
- `birth` keyed by raw `struct page *` depends on page lifetime and timely cleanup.
- `delta / 1000000U` can be zero for sub-millisecond access, so `log2l(0)` behavior depends on helper implementation in `bits.bpf.h`.

Study notes:
- The `unused` counter is incremented at allocation and decremented only when the page is later accessed, so it represents currently unaccessed read-ahead pages rather than a final-only count.
- BSS-based aggregation avoids explicit map iteration in user space.

## `sources/bcc/libbpf-tools/readahead.c`

Purpose: CLI/front-end for the `readahead` tool. It selects compatible kernel attach points across versions, loads/attaches the BPF object, waits for the requested duration, then prints unused/total page counts and a log2 histogram of access latency.

Important symbols/configuration:
- `env`: only `duration` and `verbose`.
- `readahead__set_attach_target()`: retargets the `do_page_cache_ra` probes across kernel symbol renames (`page_cache_ra_order`, `do_page_cache_ra`, `__do_page_cache_readahead`).
- `attach_access()`: enables either `folio_mark_accessed` or `mark_page_accessed`.
- `attach_alloc_ret()`: enables one of `filemap_alloc_folio_noprof`, `filemap_alloc_folio`, or `__page_cache_alloc`.
- `sig_handler()` sets `exiting`, though current control flow still relies on `sleep(env.duration)`.

Dependencies:
- Generated skeleton `readahead.skel.h`.
- Shared histogram ABI from [`readahead.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.h).
- `trace_helpers.h` for `fentry_can_attach` and `print_log2_hist`.
- libbpf object/program attach APIs.

Integration role:
- Performs version-adaptive autoload/attach selection so the same BPF object can work across multiple kernel layouts.
- Reads summary results directly from `obj->bss->hist`, which requires kernel support for mmap-able BPF global data.

Risks:
- `sleep(env.duration)` is called even when default `duration == -1`; behavior of negative `sleep` arguments is undesirable because `sleep` takes an unsigned value after conversion.
- `exiting` is set by SIGINT but never polled; Ctrl-C interrupts `sleep`, but the flag itself is unused.
- The tool hard-fails if BSS mmap support is unavailable instead of falling back to a map-based path.
- Attach-target logic is explicit and version-sensitive; future kernel renames will require updates.

Study notes:
- This file’s main complexity is compatibility handling, not data processing.
- The output text says “Hit Ctrl-C to end,” but the duration default makes that path especially important.

## `sources/bcc/libbpf-tools/readahead.h`

Purpose: shared ABI/header for the `readahead` tool.

Important symbols/configuration:
- `MAX_SLOTS` defines histogram width.
- `struct hist` holds `unused`, `total`, and `slots[MAX_SLOTS]`.

Dependencies:
- Consumed by both [`readahead.bpf.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.bpf.c) and [`readahead.c`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.c).

Integration role:
- Establishes the BSS/global-data layout used for direct user-space reads after tracing.

Risks:
- Counter fields are `__u32`; long runs or high activity could overflow.
- Histogram granularity is fixed at compile time.

Study notes:
- This is a compact ABI contract: BPF writes `hist`, user space prints it with `print_log2_hist()`.
