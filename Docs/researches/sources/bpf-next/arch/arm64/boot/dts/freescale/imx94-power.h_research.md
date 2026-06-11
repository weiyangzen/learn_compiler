# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-power.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-power.h`
- Purpose: DT binding-style header defining i.MX94 power-domain IDs and performance-domain IDs for use in DTS power/performance state references.
- Important symbols/configuration: `IMX94_PD_*` is a flat domain ID map (`ANA` through `WAKEUP`, 0..18); `IMX94_PERF_*` defines performance domains (`M33`, `M33S`, `WAKEUP`, `M70`, `M71`, `DRAM`, `HSIO`, `NPU`, `NOC`, `A55`, `DISP`).
- Dependencies/integration role: no code dependencies in-file; intended for C-preprocessed DTS includes and must stay numerically aligned with the platform power-domain/performance provider seen by firmware/kernel drivers.
- Risks/study notes: numeric values are effectively ABI; there is no count/sentinel macro, so extensions are manual; naming overlaps with i.MX95/i.MX952 but the sets differ, so cross-SoC copy/paste is risky.
