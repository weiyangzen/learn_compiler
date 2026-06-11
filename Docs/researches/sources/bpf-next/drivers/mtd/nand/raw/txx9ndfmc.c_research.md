# Research: sources/bpf-next/drivers/mtd/nand/raw/txx9ndfmc.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/txx9ndfmc.c`
Platform-data-driven TXx9 NAND controller driver supporting multiple chip selects and simple on-host Hamming ECC.

- Driver-wide state (`struct txx9ndfmc_drvdata`) holds the shared MMIO base, hold/strobe timing values, controller object, and up to four registered MTDs; each chip gets `struct txx9ndfmc_priv` with CS and MTD name.
- Hardware access is classic legacy NAND: `cmd_ctrl`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`; register addressing depends on `platform_data->shift`, and chip-select routing is embedded in `TXX9_NDFMCR_CS()`.
- ECC support is attached only for `NAND_ECC_ENGINE_TYPE_ON_HOST`; it resets/enables the controller ECC engine, reads ECC bytes from the data register, and corrects data using repeated `rawnand_sw_hamming_correct` over 256-byte slices.
- Probe is heavily platform-data dependent: bus clock, hold/SPW timings, flag bits (`DUMMYWRITE`, `USE_BSPRT`, `NO_RSTR`, `HOLDADD`), `ch_mask`, and `wide_mask` all shape initialization.
- Risks: older manual allocation/registration style, sparse error handling during multi-chip setup, no DT path in this file, and ECC scheme is fixed/weak compared with newer controllers.
