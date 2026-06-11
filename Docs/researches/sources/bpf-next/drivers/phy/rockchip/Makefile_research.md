# Research: sources/bpf-next/drivers/phy/rockchip/Makefile

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/Makefile`
- Purpose: maps Rockchip PHY Kconfig symbols to object files.
- Important symbols/config: each `obj-$(CONFIG_...) += ...o` line is the authoritative build linkage for this directory; it mirrors the Kconfig names one-to-one.
- Dependencies/integration: ties menu options to concrete drivers, including both simple one-file implementations and larger subsystem drivers like `phy-rockchip-inno-usb2.o` or `phy-rockchip-usbdp.o`.
- Risks/study notes: no composite objects here; every enabled symbol builds a single translation unit, so per-driver static tables and large mode tables stay self-contained.
