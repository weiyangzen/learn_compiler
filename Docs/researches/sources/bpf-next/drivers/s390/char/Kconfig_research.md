# Research: sources/bpf-next/drivers/s390/char/Kconfig

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/Kconfig`
- Purpose: Kconfig menu for s390 character-device drivers.
- Important symbols/config: options for `TN3270`, `TN3215`, `SCLP_*`, `HMC_DRV`, `S390_UV_UAPI`, `S390_TAPE`, `VMLOGRDR`, `VMCP`, `MONREADER`, `MONWRITER`, `S390_VMUR`; derived `CCW_CONSOLE`; `VMCP_CMA_SIZE`.
- Dependencies/integration: captures build-time dependencies on `S390`, `CCW`, `TTY`, `IUCV`, `PCI`, and selects helpers like `CRC16` and `CMA`.
- Risks/study notes: several console options are only meaningful when built-in; many defaults are `y`/`m`, so these drivers are intended to be widely present on s390 builds.
