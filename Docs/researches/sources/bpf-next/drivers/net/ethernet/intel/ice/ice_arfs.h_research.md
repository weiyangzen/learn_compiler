# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_arfs.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_arfs.h`
- Purpose: declares aRFS state structures and provides compile-time stubs when `CONFIG_RFS_ACCEL` is disabled.
- Important symbols/configuration: `enum ice_arfs_fltr_state`; `struct ice_arfs_entry`, `struct ice_arfs_entry_ptr`, and `struct ice_arfs_active_fltr_cntrs`; API surface includes init/clear/sync/rebuild/report helpers and `ice_rx_flow_steer()`.
- Dependencies: includes `ice_fdir.h` because `ice_arfs_entry` embeds `struct ice_fdir_fltr`.
- Integration role: isolates optional aRFS support behind a clean header so the rest of the driver can call into it unconditionally.
- Risks: stubbed no-op functions on !`CONFIG_RFS_ACCEL` make feature absence silent by design, so behavior differences are configuration-driven rather than call-site-driven.
- Study notes: this header is the easiest place to understand the aRFS object model before reading the deferred hardware programming in `ice_arfs.c`.
