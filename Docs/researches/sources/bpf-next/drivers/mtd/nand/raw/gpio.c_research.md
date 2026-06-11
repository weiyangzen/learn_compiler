# Research: sources/bpf-next/drivers/mtd/nand/raw/gpio.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpio.c`
- Purpose: generic GPIO-assisted NAND driver for simple memory-mapped data I/O with GPIO control lines (`CLE`, `ALE`, optional `NCE`, `RDY`, `NWP`).
- Important symbols/config: `struct gpiomtd` combines the controller, data MMIO region, optional sync MMIO region for ARM ordering, platform/DT config, and GPIO descriptors.
- Core logic: `gpio_nand_exec_op()` toggles chip-enable around a generic NAND operation; `gpio_nand_exec_instr()` maps command/address/data/wait instructions to GPIO changes plus `writeb`/`ioread*_rep`/`iowrite*_rep`; ECC defaults to software Hamming in `gpio_nand_attach_chip()`.
- Integration role: probe pulls options from DT or platform data, acquires GPIOs/resources, sets default soft ECC engine, scans one chip, optionally adjusts static partitions, and registers the MTD device.
- Dependencies: `linux/mtd/nand-gpio.h` platform data, GPIO descriptor API, OF properties like `bank-width`, `chip-delay`, and optional `gpio-control-nand,io-sync-reg`.
- Risks/study notes: correctness on ARM may depend on the optional sync register; there is no controller-side ECC or timing negotiation; chip-enable/write-protect semantics rely on board wiring and descriptor polarity.
