# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.h

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.h`
- Purpose: declaration header for the R-Car Gen2 platform-info object.
- Important symbols/config: `extern const struct renesas_usbhs_platform_info usbhs_rcar_gen2_plat_info;`
- Dependencies/integration: included by `common.c` for OF match table wiring.
- Risks/study notes: no logic; value is in showing that SoC specialization is data-driven via platform-info tables.
