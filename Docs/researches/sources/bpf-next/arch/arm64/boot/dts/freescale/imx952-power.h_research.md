# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-power.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-power.h`
- Purpose: i.MX952 power/performance binding header for DTS power-domain and performance-state references.
- Important symbols/configuration: `IMX952_PD_*` defines 21 domains, including four A55 cores plus `A55P`, and accelerator domains `GPU`, `NPU`, `VPU`; `IMX952_PERF_*` defines 12 performance classes and does not include the `ELE` class present on i.MX95.
- Dependencies/integration role: no direct code dependency beyond DTS preprocessing; IDs must line up with the kernel/firmware power-management provider for this SoC.
- Risks/study notes: this sits between i.MX94 and i.MX95 in complexity; core-count differences and the missing `ELE` performance domain make SoC-family assumptions unsafe.
