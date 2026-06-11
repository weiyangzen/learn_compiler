# Research: sources/bpf-next/drivers/mtd/nand/spi/micron.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/micron.c`
- Purpose/integration: Micron (`0x2c`) support with separate op-variant families, two OOB layouts, die selection via feature register `0xD0`, OTP info/lock helpers for `MT29F2G01ABAGD`, and chip tables for 1G/2G/4G/8G devices.
- Dependencies/risks/study: depends on core target-selection hooks and OTP helper APIs; `micron_spinand_init()` forcibly disables Micron continuous-read feature bits on some series. OTP lock/info paths have the same suspicious `if (!ret) return/goto out` structure seen in ESMT and deserve careful validation.
