# Research: sources/bpf-next/arch/sh/boot/romimage/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/romimage/Makefile`
Purpose: rules for constructing `romImage`, especially the ROM/MMC-friendly wrapper around `zImage` and zero-page data. Key symbols/config: optional `CONFIG_ROMIMAGE_MMCIF` loader object/load address, `LDFLAGS_vmlinux`, `OBJCOPYFLAGS += -j .empty_zero_page`, `piggy.o` built from `zeropage.bin` plus `zImage`. Risks/study notes: boot ABI depends on preserving only `.empty_zero_page` from the wrapper image.
