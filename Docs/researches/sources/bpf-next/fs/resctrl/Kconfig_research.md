# Research: sources/bpf-next/fs/resctrl/Kconfig

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/resctrl/Kconfig`
- **Purpose:** Kconfig definitions for the `resctrl` filesystem and related pseudo-lock/RMID allocator behavior.
- **Important symbols/config:** `RESCTRL_FS` depends on `ARCH_HAS_CPU_RESCTRL`, selects `KERNFS` and optionally `PROC_CPU_RESCTRL`. `RESCTRL_FS_PSEUDO_LOCK` depends on `RESCTRL_FS`. `RESCTRL_RMID_DEPENDS_ON_CLOSID` is an architecture-driven boolean.
- **Dependencies:** Architecture capability gates and `PROC_FS` for proc exposure.
- **Integration role:** Controls whether the resctrl filesystem and optional features are built and exposed to userspace.
- **Risks:** Feature availability is architecture- and config-dependent; pseudo-lock and RMID/CLOSID behavior are not generic.
- **Study notes:** This file is only build/config metadata here; implementation details live elsewhere.
