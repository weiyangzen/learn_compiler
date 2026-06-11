# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynosautov920.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynosautov920.h`
Exynos Auto v920 expands the automotive pattern with a very large `TOP` clock-distribution section and dedicated cluster/domain sections (`CPUCL*`, `PERIC*`, `MISC`, `HSI*`, `M2M`, `MFC`, `MFD`, `G3D`). Integration depends on distinguishing top-level distribution clocks from local consumer-domain clocks, and the suffixes `_USER`, `_NOC`, `_IP`, `_CLUSTER`, `_SWITCH` are the main guide to intended use.
