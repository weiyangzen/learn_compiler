# Research: sources/bpf-next/fs/resctrl/Makefile

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/resctrl/Makefile`
- **Purpose:** Build rules for resctrl sources.
- **Important symbols/config:** `CONFIG_RESCTRL_FS` builds `rdtgroup.o`, `ctrlmondata.o`, `monitor.o`; `CONFIG_RESCTRL_FS_PSEUDO_LOCK` adds `pseudo_lock.o`. `CFLAGS_monitor.o = -I$(src)` supports recursive `define_trace.h` include patterns.
- **Dependencies:** Pure Kbuild wiring keyed by the Kconfig symbols above.
- **Integration role:** Maps feature config to object composition for the resctrl subsystem.
- **Risks:** The custom include flag for `monitor.o` is easy to miss when moving trace definitions.
- **Study notes:** Useful as a quick index of the main implementation units for resctrl.
