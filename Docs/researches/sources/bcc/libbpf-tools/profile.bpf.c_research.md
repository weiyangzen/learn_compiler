# Research: sources/bcc/libbpf-tools/profile.bpf.c

Source group: `group-000068-854d89c810dd`
Grouped report: `Docs/researches/groups/group-000068-854d89c810dd_research.md`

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
