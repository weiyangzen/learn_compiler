# Research: sources/bpf-next/include/drm/drm_debugfs_crc.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_debugfs_crc.h`
Provides the CRC capture data structures used by CRTC debugfs CRC streams: `drm_crtc_crc_entry` and the ring-buffer state `drm_crtc_crc`. Important constants are `DRM_MAX_CRC_NR` and `DRM_CRC_ENTRIES_NR`; `drm_crtc_add_crc_entry()` is the driver-facing insertion API when debugfs is enabled. It depends on spinlocks, waitqueues, and `drm_crtc`, and integrates with the CRC hooks exposed in `drm_crtc_funcs`. Risks are queue overflow semantics, correct `values_cnt` sizing, and the compile-time stub returning `-EINVAL` without debugfs.
