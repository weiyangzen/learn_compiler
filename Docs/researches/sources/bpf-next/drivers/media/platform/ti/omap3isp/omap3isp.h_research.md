# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/omap3isp.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/omap3isp.h`
Purpose: shared bus/interface configuration header for OMAP3 ISP input links.

Important symbols/configuration: `enum isp_interface_type`; `struct isp_parallel_cfg` bitfields for sync/data polarity and BT.656; CCP2/CSI-2 lane and mode enums; `struct isp_csiphy_lane`, `struct isp_csiphy_lanes_cfg`, `struct isp_ccp2_cfg`, `struct isp_csi2_cfg`, and `struct isp_bus_cfg`.

Dependencies: only basic integer types.

Integration role: this is the configuration vocabulary for external camera bus setup. It gives higher-level ISP code a uniform way to describe parallel, CCP2, and CSI-2 ingress wiring and protocol mode.

Risks: heavy use of bitfields makes ABI/layout compiler-sensitive if ever exposed across boundaries; within the kernel it is usually fine, but callers still need to initialize carefully. The union is named explicitly because of older compiler behavior, which hints at portability constraints.

Study notes: useful as a schema/reference header; it contains no logic, only configuration shape.
