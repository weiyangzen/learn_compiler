# Research: sources/bpf-next/arch/mips/boot/dts/brcm/Makefile

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/dts/brcm/Makefile`
Purpose: Broadcom/BMIPS DTB build list. Important config: maps BMIPS built-in DT options to concrete `.dtb` files; `CONFIG_DT_NONE` still builds a broad DTB set. Integration: supports generic BMIPS fallback DT selection and standalone DTB outputs. Study note: names align with BMIPS Kconfig choices and some BCM63xx boards.
