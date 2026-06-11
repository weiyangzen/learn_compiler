# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynosautov9.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynosautov9.h`
Exynos Auto V9 binding exports a `TOP` distributor plus smaller domain sections such as `BUSMC`, `CORE`, `DPUM`, `FSYS*`, `PERIC*`, and `PERIS`. It is strongly top-centric, with many distributed clocks feeding local gate-only or small local namespaces; sparse numbering and reserved gaps look intentional, so ABI holes should be preserved.
