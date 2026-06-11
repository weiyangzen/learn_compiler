# Research: sources/bpf-next/drivers/block/Kconfig

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/Kconfig`
Purpose: top-level block-driver configuration menu.

Important symbols/configuration: `menuconfig BLK_DEV` gates the subtree; sources sub-Kconfigs for many drivers (`null_blk`, `rnull`, `mtip32xx`, `zram`, `drbd`, `rnbd`, etc.); relevant options in this subset include `ATA_OVER_ETH`, `AMIGA_FLOPPY`, and legacy block features like loop/RAM/NBD/ublk.

Dependencies/integration: controls which objects in `drivers/block/Makefile` build; some options select shared subsystems (`CDROM`, `IO_URING`, Xen front/backends).

Risks: user-visible defaults matter for build composition; several legacy/experimental drivers are explicitly flagged as deprecated or unstable.

Study notes: this file is purely config metadata; the AoE and Amiga floppy sources here are only built when their symbols are enabled.
