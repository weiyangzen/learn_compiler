# Research: sources/bpf-next/include/uapi/linux/atm_nicstar.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm_nicstar.h`
- Purpose: NICSTAR ATM driver-specific buffer pool controls/stats.
- Important symbols/configuration: ioctls `NS_GETPSTAT`, `NS_SETBUFLEV`, `NS_ADJBUFLEV`; `buf_nr`, `pool_levels`, buffer type constants.
- Dependencies/integration: uses ATM SAR private ioctl ranges.
- Risks: tuning parameters are hardware/driver-specific; count/level semantics are not standardized.
- Study notes: the focus is buffer pool management, not connection control.
