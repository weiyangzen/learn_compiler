# Research: sources/bpf-next/drivers/mmc/core/bus.h

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/bus.h`
- Purpose: internal bus-layer declarations for MMC card devices and MMC media drivers.
- Important symbols: `struct mmc_driver`, registration helpers, card allocation/add/remove prototypes, and the `MMC_DEV_ATTR()` macro for simple read-only card attributes.
- Dependencies: device/sysfs types plus `struct mmc_host` and `struct mmc_card`.
- Integration role: defines the contract that `mmcblk` and other card-level drivers implement.
- Risks/study notes: `MMC_DEV_ATTR()` hides repetitive sysfs boilerplate; useful when cross-reading card-specific attribute definitions elsewhere.
