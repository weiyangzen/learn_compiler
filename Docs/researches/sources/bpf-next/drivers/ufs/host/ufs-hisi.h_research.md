# Research: sources/bpf-next/drivers/ufs/host/ufs-hisi.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-hisi.h`
- Purpose: HiSilicon private header for sysctrl register layout, capability bits, and helper access macros.
- Important symbols: sysctrl register offsets such as `PHY_CLK_CTRL`, `UFS_SYSCTRL`, `UFS_DEVICE_RESET_CTRL`; capability flag `UFS_HISI_CAP_PHY10nm`; `struct ufs_hisi_host`; raw read/modify/write macros for sysctrl.
- Dependencies/integration: used exclusively by `ufs-hisi.c` to encode the board-level power/reset/clock ABI.
- Risks: macro-based RMW helpers lack barriers/locking semantics, so concurrent accesses would be fragile if ever introduced.
- Study notes: this header explains the opaque sysctrl bit twiddling in the `.c` implementation.
