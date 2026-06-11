# Research: sources/bcc/libbpf-tools/profile.c

Source group: `group-000068-854d89c810dd`
Grouped report: `Docs/researches/groups/group-000068-854d89c810dd_research.md`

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
