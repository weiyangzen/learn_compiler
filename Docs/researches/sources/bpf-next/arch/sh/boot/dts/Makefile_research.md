# Research: sources/bpf-next/arch/sh/boot/dts/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/dts/Makefile`
Purpose: build rule for embedding a configured DTB object into the SH boot image. Key config: `obj-$(CONFIG_BUILTIN_DTB) += $(addsuffix .dtb.o, $(CONFIG_BUILTIN_DTB_NAME))`. Integration role: converts the selected built-in DTB name list into linked objects.
