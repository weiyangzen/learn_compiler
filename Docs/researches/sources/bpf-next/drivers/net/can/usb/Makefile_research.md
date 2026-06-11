# Research: sources/bpf-next/drivers/net/can/usb/Makefile

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/usb/Makefile`
- Purpose: maps Kconfig symbols to compiled USB CAN objects/subdirectories.
- Important symbols/config: `obj-$(CONFIG_...) += ...` for each driver, including nested directories `etas_es58x/`, `kvaser_usb/`, and `peak_usb/`.
- Dependencies/integration: directly reflects `usb/Kconfig`; build inclusion is entirely symbol-driven.
- Risks/study notes: no logic here beyond build composition, but it is the authoritative manifest for which USB CAN modules live under this directory.
