# Research: sources/bpf-next/include/linux/ras.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/ras.h`
RAS hook surface for logging platform errors, debugfs exposure, AMD ATL decoding/row retirement, and ARM MPIDR-to-logical-CPU mapping. Nearly every feature is config-gated with stubs, so the integration role is “optional fault-reporting extension point,” and the main risk is assuming behavior exists when the corresponding `CONFIG_*` is off.
