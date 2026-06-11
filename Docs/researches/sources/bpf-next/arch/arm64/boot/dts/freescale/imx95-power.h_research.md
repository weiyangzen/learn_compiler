# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-power.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-power.h`
- Purpose: i.MX95 power/performance binding header, similar to the i.MX94 file but with a larger domain set.
- Important symbols/configuration: `IMX95_PD_*` covers 23 domains including `CAMERA`, six A55 core domains plus `A55P`, and accelerator/display domains (`GPU`, `NPU`, `VPU`); `IMX95_PERF_*` adds `ELE`, `GPU`, `VPU`, `CAM`, and `DISP`.
- Dependencies/integration role: meant for DTS consumers of power domains and performance states; IDs must match the underlying firmware/kernel provider ABI.
- Risks/study notes: the presence of `IMX95_PERF_ELE` and six A55 core entries distinguishes this file from `imx94-power.h` and `imx952-power.h`; no self-describing metadata exists beyond the names, so external users must know the expected cell format.
