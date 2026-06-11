# Research: sources/bpf-next/drivers/mtd/nand/raw/sharpsl.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/sharpsl.c`
Board-specific NAND driver for Sharp SL devices, built around simple MMIO control lines and small hardware Hamming ECC support.

- `struct sharpsl_nand` wraps a `nand_controller`, `nand_chip`, and one mapped I/O region; register definitions are local (`ECC*`, `FLASHIO`, `FLASHCTL`).
- `sharpsl_nand_hwcontrol` translates generic NAND control bits into board-specific `FLASHCTL` wiring; `sharpsl_nand_dev_ready` samples `FLRYBY`.
- ECC is only attached when the chip requests `NAND_ECC_ENGINE_TYPE_ON_HOST`; `sharpsl_attach_chip` sets 256-byte steps, 3 ECC bytes, strength 1, hardware reset via `ECCCLRR`, and software correction via `rawnand_sw_hamming_correct`.
- Probe depends entirely on platform data (`struct sharpsl_nand_platform_data`) for OOB layout, bad-block pattern, partition parsers, and partitions; there is no DT support in this file.
- Risks: entirely legacy-callback based, manual `ioremap`/`iounmap`/`kfree`, no explicit suspend/runtime PM, and ECC/status logic is tightly coupled to this board register block.
