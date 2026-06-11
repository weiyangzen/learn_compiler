# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_enet.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_enet.h`
Purpose: ENIC device-specific configuration block and feature/mode flag definitions read from firmware.
Important symbols/configuration: `struct vnic_enet_config` contains queue counts, MTU, interrupt mode/type/usec, loopback tag, `num_arfs`, and max ring sizes. Feature flags `VENETF_*` cover TSO/LRO/RXCSUM/TXCSUM/RSS/RSS hash types/loopback/VXLAN. Interrupt modes/types define firmware preferences.
Dependencies/integration: `enic_get_vnic_config()` reads this structure field-by-field via `CMD_DEV_SPEC`; `ENIC_SETTING()` in `enic_res.h` consumes the flags.
Risks: comments show later fields were added (`max_*_ring`, `rdma_rsvd_lkey`), so partial firmware support is expected and callers must tolerate zero/unset values.
Study notes: this is not MMIO-mapped access here; it is a logical config schema exposed through device-specific command reads.
