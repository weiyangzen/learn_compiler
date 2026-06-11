# Research: sources/bpf-next/include/uapi/linux/sched.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sched.h`
- Purpose: userspace scheduler/cloning ABI constants plus `clone3()` argument struct.
- Important symbols/config: clone/unshare flags `CLONE_*`, `UNSHARE_EMPTY_MNTNS`, `struct clone_args`, clone-args size version constants, scheduling policies `SCHED_*`, and sched_attr flag bits `SCHED_FLAG_*`.
- Dependencies/integration: consumed by `clone`, `clone3`, `unshare`, `sched_setattr`, `sched_getattr`.
- Risks: classic clone flags are 32-bit while newer `clone3` flags extend into upper 64 bits; callers must use the right syscall/struct version. Some flags are mutually constrained by kernel semantics not expressed here.
- Study notes: `clone_args` is explicitly size-versioned for forward compatibility; userspace should pass the struct size it understands.
