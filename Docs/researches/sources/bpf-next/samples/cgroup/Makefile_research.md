# Research: sources/bpf-next/samples/cgroup/Makefile

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/cgroup/Makefile`
- Purpose: tiny Kbuild fragment declaring the cgroup sample userspace binaries.
- Key pieces: `userprogs-always-y += cgroup_event_listener memcg_event_listener`; `userccflags += -I usr/include`.
- Integration/risk/study notes: this is build-system glue only; it assumes the parent kernel samples makefiles understand `userprogs-always-y`; no per-target flags or dependencies are expressed here.
