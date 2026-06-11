# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-lpm102a188a.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-lpm102a188a.c`
- Purpose: dual-DSI command-mode DRM panel driver for the JDI LPM102A188A, with one panel object coordinating two DSI links.
- Important symbols: `struct jdi_panel` stores `link1` and `link2`, shared regulators/backlight/GPIOs, and the active mode. `jdi_setup_symmetrical_split()` programs a left-right split across the two links. `jdi_write_dcdc_registers()` uses manufacturer commands (`MCS_CMD_ACS_PROT`, `MCS_PWR_CTRL_FUNC`) to change VGH/VGL divider settings.
- Configuration/data: one 2560x1800 mode is hardcoded. The driver only creates a DRM panel on the primary DSI device; the secondary device is discovered through the `link2` phandle and just gets attached to the host.
- Dependencies/integration: relies on dual-DSI helpers (`mipi_dsi_dual(...)`), two regulators (`power`, `ddi`), enable/reset GPIOs, and a backlight device from DT. Prepare/enable carefully coordinate backlight blanking, regulator timing, split setup, tear scanline, sleep exit, vendor DCDC programming, and display-on across both links.
- Risks/study notes: the driver explicitly supports only symmetrical left-right split and documents that even-odd split would need host-side coordination. Probe behavior is subtle: only the primary endpoint owns panel state, while the secondary endpoint attaches without allocating a panel. This file is a useful study target for multi-link panel orchestration and cross-link command mirroring.
