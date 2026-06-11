# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imxrt1170-pinfunc.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imxrt1170-pinfunc.h`
- Purpose: DT binding header for i.MX RT1170 pad muxing, again exposing pin functions as tuple macros for use in device tree pinctrl nodes.
- Important symbols/configuration: `IMX_PAD_SION` has the same software-input-on meaning. Macros use the same 5-cell scheme, but RT1170 names reflect multiple pad domains: `GPIO_LPSR_*`, `GPIO_SNVS_*`, `WAKEUP_DIG`, `GPIO_EMC_B*`, `GPIO_AD_*`, `GPIO_SD_B*`, `GPIO_DISP_B*`. Some tuples use raw MMIO addresses such as `0x40C94000` rather than small offsets, reflecting distinct low-power/SNVS register blocks.
- Dependencies: Standalone include guarded by `_DT_BINDINGS_PINCTRL_IMXRT1170_PINFUNC_H`; consumed by DTS and interpreted by the NXP pinctrl binding machinery.
- Integration role: Central mux catalog for a much wider peripheral surface than RT1050, including low-power pads, SNVS/wakeup pads, SEMC, FlexSPI1/2, ENET 1G/QoS, video mux/LCDIF, LPSPI, LPI2C, LPUART, SAI, EMVSIM, FlexPWM, XBAR, and GPIO mux instances.
- Risks and study notes: Mixed address styles imply the consumer must understand per-domain register spaces; mistakes here would break suspend, wake, or secure-domain pads in non-obvious ways. Macro ordering is not always by function priority because some GPIO aliases appear first. Study this file as a declarative hardware map, not logic: the interesting details are mux mode numbers, nonzero select-input registers, and repeated peripherals appearing on multiple candidate pads.
