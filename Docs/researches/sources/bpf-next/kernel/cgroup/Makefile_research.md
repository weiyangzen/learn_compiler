# Research: sources/bpf-next/kernel/cgroup/Makefile

Source group: `group-003907-67ccad8590c1`
Grouped report: `Docs/researches/groups/group-003907-67ccad8590c1_research.md`

## `sources/bpf-next/kernel/cgroup/Makefile`
Purpose: kbuild manifest for the `kernel/cgroup` subtree.

Important symbols/configuration:
- Always-built objects: `cgroup.o`, `rstat.o`, `namespace.o`, `cgroup-v1.o`, `freezer.o`.
- Feature-gated objects are added by `CONFIG_*`: `legacy_freezer.o`, `pids.o`, `rdma.o`, `cpuset.o`, `cpuset-v1.o`, `misc.o`, `dmem.o`, `debug.o`.

Dependencies:
- Controlled entirely by kernel config symbols such as `CONFIG_CGROUP_PIDS`, `CONFIG_CPUSETS`, and `CONFIG_CGROUP_DEBUG`.

Integration role:
- Establishes that `cgroup-v1.c` and `cgroup-internal.h` are part of the core cgroup kernel build, not optional legacy add-ons.
- Reveals the split between unconditional core cgroup pieces and subsystem-specific extensions.

Risks:
- Config combinations determine which controllers and legacy helpers are linked; research on cgroup behavior must account for compile-time presence.
- `cpuset-v1.o` being separate from `cpuset.o` indicates version-specific logic can diverge at build time.

Study notes:
- This file is useful for scoping the cgroup subsystem surface and spotting which controllers have dedicated source files in this directory.
