# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.h`
- Purpose: declares the CSI PHY wrapper object and its lifecycle helpers.
- Important symbols/config: `struct isp_csiphy` with `mutex`, owning `entity`, associated `csi2`, regulator `vdd`, register-space selectors `cfg_regs`/`phy_regs`, and `num_data_lanes`.
- Dependencies: includes `omap3isp.h`; forward-declares `isp_csi2_device` and `regulator`.
- Integration role: this header is the coordination point between sensor bus configuration, CSI2/CCP2 acquisition, and low-level PHY power/routing code.
- Risks: ownership is runtime-enforced rather than type-enforced; `entity` doubles as both lock-protected owner marker and source of pipeline/buscfg during release.
- Study notes: `cfg_regs` and `phy_regs` are not raw MMIO pointers but enum/index-like selectors consumed by `isp_reg_*` helpers.
