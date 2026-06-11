# Research: sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init-synopsys.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init-synopsys.c`
- Purpose: helper module for newer Broadcom Synopsys-based USB controller/PHY blocks, supplying family-specific init/uninit ops used by a larger USB PHY driver.
- Important symbols: `brcm_usb_init_params` is not defined here but is the integration contract; this file fills `params->ops` in `brcm_usb_dvr_init_{74110,7216,7211b0}()`. Key helpers are `usb_init_common_{7211b0,7216,74110}()`, `usb_uninit_common_*()`, `usb_init_xhci()`, and 7211b0-specific MDIO/USB2 eye-fix routines.
- Dependencies: Broadcom STB USB helper macros from `"phy-brcm-usb-init.h"`, optional syscon regmap for PIARBCTL, multiple MMIO regions supplied through `params->regs`.
- Integration role: not a standalone driver; it packages family-specific power, wake, clock-switch, PHY/BDC/XHCI reset, dual-role selection, and analog tuning logic for the parent Broadcom STB USB driver.
- Risks: much behavior depends on external `params` fields and helper macros not shown here. Several paths branch on `wake_enabled`, `supported_port_modes`, and presence of optional register blocks; misuse by the parent could leave hardware half-configured. 7211b0 MDIO access spins on busy bits without timeout helpers.
- Study notes: the main value is in the ops tables at the bottom. To understand runtime flow, map which parent calls `init_ipp`, `init_common`, `init_xhci`, `uninit_common`, `uninit_xhci`, and dual-role accessors.
