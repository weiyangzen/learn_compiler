# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.c`
- Purpose: R-Car Gen3 platform glue, mainly low-power and PLL-related register sequencing around `LPSTS`, `UGCTRL`, `UGCTRL2`, and `UGSTS`.
- Important symbols/config: 32-bit helpers `usbhs_write32/read32()`, `usbhs_rcar3_power_ctrl()`, `usbhs_rcar3_power_and_pll_ctrl()`, and exported `usbhs_rcar_gen3_plat_info` / `usbhs_rcar_gen3_with_pll_plat_info`.
- Dependencies/integration: chosen by compatible string from `common.c`; enables multi-clock and USB-DMAC driver parameters for Gen3 families.
- Risks/study notes: `usbhs_rcar3_power_and_pll_ctrl()` polls for `UGSTS_LOCK` but never reports timeout failure; `UGCTRL2` requires reserved bits to remain fixed, so helper use is important.
