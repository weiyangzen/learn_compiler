# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.c`
- Purpose: debugfs control plane for PF/VF SR-IOV administration and migration I/O.
- Important symbols: root/PF/VF population helpers, boolean write adapters to PF/VF control calls, `lockdown_vfs_enabling` open/release semantics, and raw `migration_data`/`migration_size` files.
- Dependencies/integration: glues debugfs to runtime PM, PF control APIs, PF migration read/write, PF service summaries, and per-tile SR-IOV debugfs.
- Risks: many commands are side-effecting writes to debugfs. File-private and inode-private assumptions are central. Migration data files are non-seekable one-shot streams.
- Study notes: path layout is well documented in comments; useful for operator workflow mapping.
