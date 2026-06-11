# Research: sources/bpf-next/drivers/iio/chemical/ens160_core.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/ens160_core.c`
Common ENS160 core with direct reads, optional trigger/IRQ setup, firmware version fetch, and suspend/resume mode changes. Important symbols are `ens160_chip_init()`, operational modes (`RESET`, `IDLE`, `STANDARD`, `DEEP_SLEEP`), `ENS160_REG_CONFIG` interrupt bits, and the two-channel scan buffer for TVOC and eCO2. Integration role is the family logic reused by I2C and SPI wrappers; risks are modest, mainly that initialization treats device status validity as a hard gate and that trigger use depends on proper IRQ-backed config toggling.
