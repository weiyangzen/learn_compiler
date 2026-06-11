# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/Makefile

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/Makefile`
- Purpose: object composition for the `rtw89` family.
- Important symbols/configuration: `rtw89_core.o` aggregates major subsystems; `wow.o` is included only under `CONFIG_PM`; per-chip modules (`rtw89_8851b.o`, `rtw89_8852a.o`, etc.) pull in chip tables/RFK code; transport modules `rtw89_pci.o` and `rtw89_usb.o`.
- Dependencies: entirely driven by Kconfig symbols such as `CONFIG_RTW89_CORE`, `CONFIG_RTW89_8852C`, `CONFIG_RTW89_USB`, and `CONFIG_RTW89_DEBUG`.
- Integration role: defines the link-time modularization boundary between core, transport, and chip-specific pieces.
- Risks/study notes: `rtw89_usb` currently builds only `usb.o`, so any USB support assumptions must be checked against that single implementation unit.
