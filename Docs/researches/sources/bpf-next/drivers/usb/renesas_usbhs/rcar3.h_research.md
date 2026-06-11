# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.h

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.h`
- Purpose: declaration header for the two R-Car Gen3 platform-info variants.
- Important symbols/config: externs for `usbhs_rcar_gen3_plat_info` and `usbhs_rcar_gen3_with_pll_plat_info`.
- Dependencies/integration: included by `common.c` for OF match binding.
- Risks/study notes: no behavior, but distinguishes boards needing explicit PLL reset release from those that do not.
