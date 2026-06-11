# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/sched.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/sched.h`
- Purpose: defines clone/unshare flags, `clone3` argument ABI, scheduling policy IDs, and `sched_{set,get}attr` flag bits.
- Important symbols/configuration: `CLONE_*` low 32-bit flags plus `CLONE_CLEAR_SIGHAND`/`CLONE_INTO_CGROUP`; versioned `struct clone_args`; scheduling classes `SCHED_NORMAL` through `SCHED_EXT`; `SCHED_FLAG_*` capability bits and combined masks.
- Dependencies: includes `linux/types.h`; `struct clone_args` relies on `__aligned_u64` ABI types.
- Integration role: essential for decoding task creation and scheduler syscalls, especially modern `clone3` traces where field order, size versioning, and flag meanings matter.
- Risks: `clone` flags have mixed applicability across `clone`, `clone3`, and `unshare`, and `CSIGNAL` overlaps with low bits. The size-versioned `clone_args` ABI means consumers must key interpretation off supplied struct size.
- Study notes: pay attention to which flags are valid only for `clone3`, which are shared with `unshare`, and how `CLONE_ARGS_SIZE_VER*` encodes ABI growth.
