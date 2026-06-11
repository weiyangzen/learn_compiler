# Research: sources/bpf-next/include/dt-bindings/clock/hi3660-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi3660-clock.h`
Hi3660 exposes several independent namespaces in one header: `crgctrl`, `pmuctrl`, `pctrl`, `sctrl`, `iomcu`, and stub clocks. The file’s purpose is ABI unification for DTS includes, but integration depends on matching each numeric set to the correct provider node; the main risk is treating the shared low-valued IDs in different blocks as globally unique.
