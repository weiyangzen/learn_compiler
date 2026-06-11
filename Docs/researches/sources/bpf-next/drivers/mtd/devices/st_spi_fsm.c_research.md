# Research: sources/bpf-next/drivers/mtd/devices/st_spi_fsm.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/st_spi_fsm.c`
- Purpose: Full-featured MTD driver for ST’s FSM serial flash controller, with programmable sequences for many SPI NOR read/write/erase modes and vendor-specific quirks.
- Important symbols: `struct stfsm_seq` models hardware sequence descriptors; `flash_types[]` combines JEDEC IDs, geometry, capability flags from `serial_flash_cmds.h`, max frequency, and optional per-vendor config callbacks; `stfsm_prepare_rw_seq()` synthesizes controller sequences from capability descriptors; `stfsm_read()/write()/erase_sector()` push/pull FIFO data and execute sequences; vendor config hooks (`stfsm_n25q_config`, `stfsm_mx25_config`, `stfsm_s25fl_config`, `stfsm_w25q_config`) handle QE bits, 32-bit addressing, dummy cycles, DYB locks, and error flags.
- Dependencies: platform bus, clocks, syscon/regmap boot-mode metadata, MTD core, `spi-nor.h`, controller MMIO/FIFO contract, shared serial-flash command header.
- Integration role: This is both flash-probe logic and controller backend; it converts a capable FSM engine into an MTD NOR device while negotiating the best supported bus mode for each chip.
- Risks/study notes: a lot of behavior is encoded in tables and flags, so small mistakes in capability bits can generate invalid hardware sequences; boot-from-SPI reset handling is explicitly subtle, especially around persistent 32-bit-address or quad-enable state; FIFO clearing and direction-switch delays are hardware-workaround heavy and important for stability.
