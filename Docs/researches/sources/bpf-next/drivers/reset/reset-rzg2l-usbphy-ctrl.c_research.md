# Research: sources/bpf-next/drivers/reset/reset-rzg2l-usbphy-ctrl.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-rzg2l-usbphy-ctrl.c`
- Purpose: Renesas RZ/G2L USB PHY reset controller for two PHY ports plus related power-ready/syscon plumbing and a child VBUS-regulator platform device.
- Key symbols: port reset bits in `RESET`; `rzg2l_usbphy_ctrl_assert/deassert/status()` manipulate per-port bits and shared PLL reset under a spinlock; `rzg2l_usbphy_ctrl_pwrrdy_init()` optionally acquires a syscon-backed `pwrrdy` regmap field from `renesas,sysc-pwrrdy`.
- Dependencies/integration: uses MMIO + regmap, external reset line `rstc`, runtime PM, OF match data flag `RZG2L_USBPHY_CTRL_PWRRDY`, and registers a secondary platform device `"rzg2l-usb-vbus-regulator"`.
- Risks/study notes: suspend warns if ports are still deasserted; `pwrrdy` mask must be 1 bit; teardown/error paths carefully reassert parent reset and disable PM, so regressions are likely around ordering between `pwrrdy`, PM, and external reset.
