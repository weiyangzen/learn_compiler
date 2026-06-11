# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_defines.h

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_defines.h`
- Purpose: central register/bitfield constant header for the Intel `igc` driver. It encodes MMIO register semantics, descriptor layouts, PHY/NVM values, WoL flags, interrupt bits, TSN/PTP/PTM controls, and speed/duplex advertisement values.
- Important symbols/configuration: descriptor alignment requirements (`REQ_{TX,RX}_DESCRIPTOR_MULTIPLE`), error codes (`IGC_ERR_*`), link/speed constants (`IGC_STATUS_SPEED_*`, `ADVERTISE_*`), interrupt masks (`IGC_ICR_*`, `IGC_IMS_*`), NVM/flash control (`IGC_EECD_*`, `IGC_NVM_*`), RX/TX buffer sizing via `FIELD_PREP`, TSN queueing controls (`IGC_TQAV*`, `IGC_TXQCTL_*`), EEE/LTR/PTM controls.
- Dependencies: relies on `<linux/bitfield.h>` for `BIT`, `GENMASK`, `FIELD_PREP`; consumed broadly by MAC/PHY/NVM/ethtool/diagnostic code.
- Integration role: this file is the hardware ABI vocabulary for the rest of the driver. Higher-level code manipulates registers almost entirely through these symbolic masks/shifts.
- Risks/study notes: mixed legacy hex literals and newer `BIT/GENMASK/FIELD_PREP` helpers make review harder; several groups are highly hardware-specific and easy to misuse if masks/shifts are combined incorrectly. This header is also where queue-count assumptions appear implicitly (`4` queues, `MAX_MTA_REG`, TSN queue limits).
