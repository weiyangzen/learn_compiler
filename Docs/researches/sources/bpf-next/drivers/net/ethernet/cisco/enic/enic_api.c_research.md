# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_api.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_api.c`
- Purpose: exports one serialized proxy helper for issuing devcmds on behalf of a VF index through a parent netdev.
- Important symbols: `enic_api_devcmd_proxy_by_index()` waits until `enic_api_busy` clears, then takes `devcmd_lock`, brackets `vnic_dev_cmd()` with `vnic_dev_cmd_proxy_by_index_start/end()`, and returns firmware command status.
- Dependencies: uses `struct enic` from `netdev_priv`, hidden vNIC command APIs, and is exported with `EXPORT_SYMBOL` for external in-kernel consumers.
- Integration role: bridges ENIC’s private locking/proxy model to other modules needing VF-oriented devcmd access.
- Risks/study notes: the busy wait on `enic_api_busy` is a spin loop with `cpu_relax()`; correctness depends on callers tolerating that wait and on `enic_set_api_busy()` in reset paths.
