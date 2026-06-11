# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_fid.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_fid.c`
- Purpose: central FID/rFID lifecycle, lookup, flooding, VLAN/VNI mapping, and per-port `{Port, VID} -> FID` management for multiple bridge/flooding modes.
- Core model:
  - `mlxsw_sp_fid` is the common object with refcounting, FID index/offset, optional RIF, optional VNI/NVE state, and ordered `port_vid_list`.
  - `mlxsw_sp_fid_family` is the per-type strategy object: index allocation, configure/deconfigure, compare, map/unmap, VNI/NVE handling, flood-table setup, and optional per-port RFID initialization.
  - `mlxsw_sp_fid_core` owns global lookup tables (`fid_ht`, `vni_ht`), family registry, and per-port virtual-mode mapping counts.
- Supported families visible here:
  - 802.1Q VLAN FIDs, 802.1D bridge FIDs, dummy FID, and router FIDs (rFIDs).
  - Separate templates exist for Spectrum-1, Spectrum-2 controlled flooding, and Spectrum-2 CFF mode.
- Important integration behavior:
  - `mlxsw_sp_fid_get()/put()` create, configure, hash-register, refcount, and destroy FIDs.
  - RIF attach/detach (`mlxsw_sp_fid_rif_set/unset()`) updates SFMR, SVFA, and REIV programming so ingress/egress VID mappings reflect the active router interface.
  - Flood membership is abstracted through flood profiles and PGT mids; controlled mode and CFF compute mids differently.
  - Per-port VID mapping may transition ports between regular VLAN mode and “virtual port” mode depending on whether port-specific FID mappings are active.
- Dependencies:
  - Strong coupling to router objects (`mlxsw_sp_rif`, nexthop/NVE helpers), switch register programming (`SFMR`, `SVFA`, `SMPE`, `REIV`, `SFGC`, `SFFP`), PGT allocator/helpers, and Linux bridge/VLAN helpers.
  - Uses `rhashtable`, `refcount_t`, lists, bitmaps.
- Risks / study notes:
  - This file is strategy-heavy; understanding `ops` differences between controlled and CFF modes is essential.
  - Port mode transitions (`mlxsw_sp_port_vp_mode_trans()` / `_vlan_mode_trans()`) are rollback-sensitive and interleave mapping state with hardware mode.
  - VNI and NVE flood index state are mirrored in both software flags and hardware tables; failure paths carefully undo hash insertion and register writes.
  - Flood-table sizing and base computation differ materially for 802.1D/802.1Q families vs rFIDs, especially under CFF.
