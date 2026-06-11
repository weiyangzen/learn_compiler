# Research: sources/bpf-next/arch/arm64/boot/dts/broadcom/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/broadcom/Makefile`
Purpose: Broadcom DT manifest root, including Raspberry Pi-family DTBs and Broadcom subtrees. Important configuration is `DTC_FLAGS := -@` to enable overlay support and `subdir-y += bcmbca/northstar2/stingray`; risk/study point is that overlay-capable DT compilation is globally enabled for this subtree.
