# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.c`
- Purpose: Builds per-tile SR-IOV PF debugfs under `.../sriov/{pf,vfN}/tileN/` for quota/spare inspection and mutation.
- Important symbols/config: Dentry-private extraction helpers, info files for PF GGTT/VRAM provisioning, macro-generated writable quota files (`ggtt_quota`, `vram_quota`, `ggtt_spare`, `vram_spare`), and `xe_tile_sriov_pf_debugfs_populate()`.
- Dependencies/integration/risk/study: Integrates with PF config backends, per-GT SR-IOV debugfs, runtime PM, and custom-mode switching (`xe_sriov_pf_provision_set_custom_mode()` after successful writes). Risks: uses `debugfs_create_file_unsafe()` and direct config-set calls, so it is a powerful debug/admin surface rather than a hardened ABI.
