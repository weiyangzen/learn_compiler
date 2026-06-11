# Research: sources/bpf-next/arch/microblaze/boot/dts/linked_dtb.S

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/boot/dts/linked_dtb.S`
Purpose: embeds `arch/microblaze/boot/dts/system.dtb` into the `__fdt_blob` section via `.incbin`. This is the binary-ABI point that makes `simpleImage.<dt>` self-contained.
