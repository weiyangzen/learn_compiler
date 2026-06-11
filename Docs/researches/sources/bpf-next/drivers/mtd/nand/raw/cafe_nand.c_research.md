# Research: sources/bpf-next/drivers/mtd/nand/raw/cafe_nand.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/cafe_nand.c`
- Purpose: PCI NAND driver for the OLPC CAFÉ / Marvell `88ALP01` controller using the legacy raw-NAND command interface plus controller-specific DMA and Reed-Solomon ECC handling.
- Important symbols/config:
  - `struct cafe_priv` stores MMIO base, DMA buffer/address, cached control words `ctl1/ctl2`, and RS codec state.
  - Module parameters (`usedma`, `skipbbt`, `debug`, `regdebug`, `checkecc`, `timing[]`) materially change behavior.
  - `cafe_nand_cmdfunc()` is the central legacy command sequencer; ECC correction is in `cafe_nand_read_page()`.
  - Custom BBT descriptors differ for 2 KiB vs 512-byte page devices.
- Dependencies/integration:
  - Depends on PCI, MTD/raw NAND legacy callbacks, `rslib` (`init_rs_non_canonical`, `decode_rs16`), coherent DMA, and partition probing via `cmdlinepart`/`RedBoot`.
  - `attach_chip` allocates DMA, sets ECC geometry (`bytes=14`, `strength=4`), installs BBT descriptors and OOB layout, then higher layers use normal `nand_scan()`.
- Risks:
  - The driver is heavily legacy: polling loops in `cafe_nand_cmdfunc()` dominate completion, while the IRQ handler mainly acks status.
  - ECC correction code manually maps 12-bit RS symbols into payload/OOB bytes; this is fragile and hard to audit.
  - DMA is intentionally disabled during identification and later re-enabled, so behavior depends on attach ordering.
- Study notes: understand the controller by tracing `cafe_nand_cmdfunc()` first, then `cafe_nand_read_page()` for ECC flow, then `cafe_nand_attach_chip()` for final geometry/BBT decisions. The `ctl2` bit `BIT(30)` is the autogenerate-ECC switch for writes.
