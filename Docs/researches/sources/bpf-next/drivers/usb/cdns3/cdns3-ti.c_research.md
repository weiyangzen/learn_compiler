# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-ti.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-ti.c`
- Purpose: TI-specific wrapper for Cadence USBSS, handling wrapper-register reset/init, clock rate encoding, DT-driven options, child population, and runtime PM resume reinitialization.
- Important symbols:
  - `struct cdns_ti`: wrapper MMIO base, USB2/LPM clocks, encoded USB2 refclk rate, and DT option flags (`usb2_only`, `vbus_divider`).
  - `cdns_ti_rate_table[]`: supported USB2 refclk frequencies in kHz; probe maps clock rate to a hardware code.
  - `cdns_ti_reset_and_init_hw()`: asserts reset, writes static config, sets USB2-only and neutral modestrap, then deasserts reset.
  - `cdns_ti_pdata`: injects `CDNS3_DRD_SUSPEND_RESIDENCY_ENABLE` quirk for the child core.
- Dependencies:
  - Clocks, runtime PM, OF child population, `core.h`.
- Integration role:
  - Another parent wrapper that normalizes SoC-specific wrapper state before spawning the generic `cdns,usb3` child.
  - Runtime resume rechecks/reset-initializes the wrapper if the hardware no longer looks initialized.
- Risks:
  - Probe hard-fails on unsupported `usb2_refclk` rates; the allowed table is explicit and narrow.
  - `cdns_ti_runtime_resume()` infers reset state from `USBSS_W1` bits; stale or partial state could trigger unexpected reinit.
  - Uses a fixed “mode none” modestrap in wrapper init; actual role handling is deferred to the generic child/DRD logic.
- Study notes:
  - The main value here is the wrapper-register programming and PM quirk injection; controller functionality remains in the common core.
  - Compare with `cdns3-imx.c` to see the shared pattern: wrapper init + `of_platform_populate()` + child platform data.
