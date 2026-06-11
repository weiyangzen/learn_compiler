# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.h

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.h`
- Purpose: declarations and timer helpers for ENIC classifier/RFS support.
- Important symbols: `ENIC_CLSF_EXPIRE_COUNT`, filter/table function prototypes, and inline timer start/stop wrappers gated by `CONFIG_RFS_ACCEL`.
- Dependencies: depends on `enic.h` and `vnic_dev.h`.
- Integration role: lightweight interface used by main open/stop paths and ethtool RX classifier queries.
- Risks/study notes: when `CONFIG_RFS_ACCEL` is off, timer helpers become no-ops and RX flow steering entry points disappear.
