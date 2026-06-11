# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_nic.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_nic.h`
Purpose: bitfield schema for `CMD_NIC_CFG` and helper to assemble it.
Important symbols/configuration: masks/shifts for RSS default CPU, RSS hash type/bits/base CPU, RSS enable, TSO IPID split, and ingress VLAN strip. `vnic_set_nic_cfg()` packs these into a `u32`.
Dependencies/integration: `enic_set_nic_cfg()` uses this helper before issuing `CMD_NIC_CFG`/`CMD_NIC_CFG_CHK`.
Risks: no validation of caller-provided bit ranges beyond masking; out-of-range values are truncated.
Study notes: use together with `vnic_dev_capable_rss_hash_type()` and `CMD_CAPABILITY` comments to understand what firmware should accept.
