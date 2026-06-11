# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispreg.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispreg.h`
- Purpose: central register-offset and bitfield definition header for the OMAP3 ISP core and submodules visible in this subset: CCP2, CCDC, SBL, HIST, H3A, PREV, RSZ, CSI2, CSI PHY, and SoC camera-routing control registers.
- Important symbols/config: module base offsets and hundreds of register-field macros such as `ISPCCP2_*`, `ISPCSI2_*`, `ISPCSIPHY_*`, `ISPHIST_*`, `ISPH3A_*`, `ISPPRV_*`, `ISPSBL_*`. Many driver decisions in the `.c` files are direct translations of these masks/shifts.
- Dependencies: pure macro header; consumed by all hardware-facing implementation files in this manifest.
- Integration role: this file is effectively the hardware ABI for the driver. It encodes revision-specific differences, packed field layouts, power/interrupt bits, and table addresses needed for MMIO programming.
- Risks: correctness depends on the macros exactly matching silicon/TRM. Some macros encode revision-specific semantics in shared names, so misuse across revisions is possible. There are a few dense or easy-to-misread definitions, for example multi-purpose register fields and overlapping comments for 3430 vs 3630 behavior.
- Study notes: when analyzing any module here, first map helper writes back to the relevant macro family in this header. The driver style is mostly “compose a `u32` using shifts/masks from `ispreg.h`, then `isp_reg_writel()`”, so this header is the authoritative reference for visible hardware behavior.
