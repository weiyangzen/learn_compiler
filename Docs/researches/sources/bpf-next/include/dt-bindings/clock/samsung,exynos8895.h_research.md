# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynos8895.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynos8895.h`
Exynos8895 is another multi-provider Samsung binding, heavy on `TOP` and domain-specific CMU blocks (`PERIS`, `FSYS0/1`, `PERIC0/1`). The file mostly enumerates muxes, derived outputs, and gates, especially for buses and USI/UART peripherals; study it by CMU section because numbers are local to each provider, not globally unique.
