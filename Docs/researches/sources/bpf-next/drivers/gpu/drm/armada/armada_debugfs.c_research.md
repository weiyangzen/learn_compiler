# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_debugfs.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_debugfs.c`
Adds debugfs for GEM linear allocator state and per-CRTC register inspection/modification. Important symbols are `armada_debugfs_gem_linear_show()`, `armada_debugfs_crtc_reg_show()`, `armada_debugfs_crtc_reg_write()`, and `armada_drm_debugfs_init()`. Risk/study note: `armada-regs` permits raw register writes in a narrow range, so it is a powerful but hazardous live-debug interface.
