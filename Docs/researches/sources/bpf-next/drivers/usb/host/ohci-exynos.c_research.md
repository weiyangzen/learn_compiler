# Research: sources/bpf-next/drivers/usb/host/ohci-exynos.c

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-exynos.c`
- Purpose: Samsung Exynos OHCI platform glue that adds clock/PHY lifecycle handling, DT PHY discovery, legacy-binding compatibility, and suspend/resume around the generic OHCI host driver.
- Important symbols/config: `struct exynos_ohci_hcd` stores the controller clock, saved `of_node`, up to three PHY handles, and a `legacy_phy` flag; `exynos_ohci_get_phy()` supports both modern `phys` bindings and legacy per-child PHY nodes.
- Dependencies: generic OHCI core, Linux clk and phy frameworks, platform/OF APIs, and DT compatible `"samsung,exynos4210-ohci"`.
- Integration role: probe coerces a 32-bit DMA mask, allocates the HCD, gets PHYs and `usbhost` clock, maps registers/IRQ, powers PHYs, temporarily suppresses `of_node` for legacy binding conflicts, then registers the HCD; PM callbacks power down PHYs and clock around `ohci_suspend()`/`ohci_resume()`.
- Risks: PHY handling assumes fixed `PHY_NUMBER == 3` and iterates all slots during enable/disable, so correctness depends on how missing entries are represented; the temporary `pdev->dev.of_node = NULL` workaround is invasive and easy to overlook; resume ignores the return value of `clk_prepare_enable()`.
- Study notes: most logic is glue, not OHCI core behavior; the main thing to study is how PHY acquisition supports both old and new DT conventions and why `of_node` is intentionally rewritten during probe.
