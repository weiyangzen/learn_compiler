# Research: sources/bpf-next/arch/xtensa/boot/boot-redboot/Makefile

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/boot-redboot/Makefile`
Purpose: RedBoot-oriented compressed image builder.
Key pieces: adds gzipped kernel as `image` section into `zImage.o`, links with boot loader libs, and objcopies `zImage.redboot`.
Integration/risk/study: build differs from `boot-elf` by requiring decompression support and RedBoot loader code.
