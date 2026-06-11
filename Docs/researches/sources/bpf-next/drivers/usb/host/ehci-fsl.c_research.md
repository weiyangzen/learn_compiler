# Research: sources/bpf-next/drivers/usb/host/ehci-fsl.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-fsl.c`
- Purpose: Freescale SoC EHCI host driver with substantial SoC-specific PHY, endian, OTG, erratum, suspend/resume, and deep-sleep handling.
- Important symbols/config: `fsl_ehci_drv_probe()`, `ehci_fsl_setup_phy()`, `ehci_fsl_usb_setup()`, `ehci_fsl_setup()` override, `ehci_fsl_priv` for saved PHY control, and optional MPC512x-specific suspend/resume save-restore path.
- Dependencies/integration: requires `fsl_usb2_platform_data`; integrates with generic EHCI via `ehci_fsl_overrides.reset`; uses `ehci-fsl.h` register definitions, Freescale platform callbacks (`pdata->init/exit`), OTG PHY helpers, and deep-sleep helpers like `fsl_deep_sleep()`.
- Risks: many paths depend on board-supplied platform data and controller version flags; register access uses big-endian non-EHCI sideband registers; errata flags materially change PHY setup and suspend behavior.
- Study notes: this is the most SoC-specific EHCI glue in the set; read it as “generic EHCI reset/setup plus Freescale USB block bring-up and PM restoration.”
