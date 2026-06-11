# Research: sources/bpf-next/drivers/mtd/Kconfig

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/Kconfig`
Purpose: top-level Kconfig menu for the MTD subsystem and its user-facing translation layers.

Important symbols/configuration: `MTD` is the root tristate and implies `NVMEM`; `MTD_TESTS` is intentionally module-only and flagged dangerous; block-oriented consumers are split among `MTD_BLOCK`, `MTD_BLOCK_RO`, `FTL`, `NFTL`, `INFTL`, `RFD_FTL`, `SSFDC`, `SM_FTL`, `MTD_SWAP`; crash-log paths are `MTD_OOPS` and `MTD_PSTORE`; `MTD_PARTITIONED_MASTER` changes the partition/master exposure model; `MTD_VIRT_CONCAT` depends on that altered model.

Dependencies: downstream menus sourced from `parsers`, `chips`, `maps`, `devices`, `nand`, `lpddr`, `spi-nor`, `ubi`, `hyperbus`; many options gate on `BLOCK`, `SWAP`, `PSTORE_BLK`, or NAND core/ECC symbols.

Integration role: drives which MTD core pieces, translation layers, and subdirectories get compiled and exposes the policy decisions that the Makefiles consume.

Risks: several options expose destructive or weakly safe behavior (`MTD_TESTS`, writable block emulation, NFTL write support, swap-on-MTD). `MTD_PARTITIONED_MASTER` changes device topology semantics, which can affect userspace assumptions.

Study notes: read this together with `drivers/mtd/Makefile`; the Kconfig naming maps directly onto object inclusion. The comments make the intended safety boundaries explicit.
