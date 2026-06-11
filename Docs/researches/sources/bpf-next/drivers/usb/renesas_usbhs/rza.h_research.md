# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rza.h

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rza.h`
- Purpose: declaration header for RZ/A and RZ/G2L platform-info objects.
- Important symbols/config: externs for `usbhs_rza1_plat_info`, `usbhs_rza2_plat_info`, and `usbhs_rzg2l_plat_info`.
- Dependencies/integration: lets `common.c` reference SoC-specific platform data without embedding definitions.
- Risks/study notes: only declarations are visible here; behavior for `rza2` and `rzg2l` lives outside this prompt.
