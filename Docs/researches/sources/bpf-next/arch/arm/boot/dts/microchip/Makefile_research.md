# Research: sources/bpf-next/arch/arm/boot/dts/microchip/Makefile

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/microchip/Makefile`
- Purpose: Kbuild manifest for Microchip ARM device trees under `arch/arm/boot/dts/microchip`.
- Important configuration: `DTC_FLAGS_<board> := -@` enables symbol generation needed for overlays on the listed AT91/SAMA boards; `dtb-$(CONFIG_...) += ...` binds DTB outputs to SoC Kconfig selections.
- Dependencies: depends on kernel Kbuild `dtb-*` conventions, `dtc`, and matching `.dts` sources elsewhere in the directory tree.
- Integration role: gates which Microchip DTBs get built for AT91RM9200, AT91SAM9, SAM9X60, SAM9X7, SAM_V7, SAMA7D65, SAMA7G5, and LAN966 families.
- Risks: overlay-capable boards are opt-in one by one; adding a new overlay-capable DTS without matching `DTC_FLAGS_* := -@` will produce incomplete overlay metadata. Long board lists are also easy to drift from actual source inventory.
- Study notes: this file is pure build wiring; the signal to extract is board-family coverage and which boards explicitly support overlays.
