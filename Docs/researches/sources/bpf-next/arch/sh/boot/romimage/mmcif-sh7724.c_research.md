# Research: sources/bpf-next/arch/sh/boot/romimage/mmcif-sh7724.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/romimage/mmcif-sh7724.c`
Purpose: SH7724-specific ROM loader that reads `romImage` blocks from MMC into RAM. Key symbols: `mmcif_loader()`, pin/clock control register constants, `MMCIF_PROGRESS_*`. Dependencies/integration: calls `mmcif_update_progress()`, `sh_mmcif_boot_init()`, and `sh_mmcif_boot_do_read()` from external MMCIF support, and is selected by `CONFIG_ROMIMAGE_MMCIF`. Risks/study notes: hard-codes source block 512 and board-specific pinmux/clock sequencing; it assumes `no_bytes` can be rounded to `SH_MMCIF_BBS` blocks safely.
