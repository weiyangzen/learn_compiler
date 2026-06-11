# Research: sources/bpf-next/drivers/mtd/nand/raw/ndfc.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ndfc.c`
- Purpose/integration: OF platform driver for the IBM/PPC NDFC controller. It binds one flash child, sets legacy raw-NAND callbacks, enables simple hardware ECC, scans the chip, and registers the MTD device.
- Important symbols/deps: `struct ndfc_controller`, `ndfc_select_chip()`, `ndfc_hwcontrol()`, `ndfc_ready()`, `ndfc_enable_hwecc()`, `ndfc_calculate_ecc()`, `ndfc_chip_init()`, `ndfc_probe()`. Uses NDFC register block accessors, `rawnand_sw_hamming_correct`, 32-bit optimized data paths, DT `reg`/`ccr`/`bank-settings`, and `nand_scan()`.
- Risks/study notes: the driver advertises controller support for multiple chip selects via a static array, but each instance still binds just one flash child. Data buffer helpers cast to `u32 *` and assume aligned/page-oriented transfers; `remove()` unregisters/cleans up but does not visibly `iounmap()` the `of_iomap()` mapping.
