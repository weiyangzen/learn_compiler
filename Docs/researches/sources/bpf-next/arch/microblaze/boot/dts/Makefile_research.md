# Research: sources/bpf-next/arch/microblaze/boot/dts/Makefile

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/boot/dts/Makefile`
Purpose: DTB build/selection logic for MicroBlaze boot images. It defaults to `system.dtb`, optionally builds `linked_dtb.o`, copies a selected `$(DTB).dtb` into `system.dtb`, and sets `DTC_FLAGS := -p 1024`. Study note: the copy rule means the linked assembly always consumes `system.dtb`, regardless of original DTS name.
