# Research: sources/bpf-next/drivers/gpu/drm/drm_debugfs_crc.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_debugfs_crc.c`
- Purpose: debugfs ABI and buffering support for per-CRTC frame CRC capture, allowing userspace to choose a CRC source and read sampled CRC entries.
- Important symbols/configuration: debugfs files `crc/control` and `crc/data`, `drm_debugfs_crtc_crc_add()`, `drm_crtc_add_crc_entry()`, `crtc_crc_open()/release()/read()/poll()`, circular buffer sizing via `DRM_CRC_ENTRIES_NR`, and driver hooks `set_crc_source`, `verify_crc_source`, optional `get_crc_sources`.
- Dependencies: debugfs, wait queues, circular-buffer macros, spinlocks, current CRTC active state for atomic drivers, and driver callback implementations for source verification and hardware enable/disable.
- Integration role: this is the common transport/buffering layer; drivers only need to expose supported sources and feed samples. Tests and validation tooling then consume CRCs through a stable debugfs format.
- Risks: source switching is serialized by `crc->opened`, but the code still depends on driver correctness when enabling/disabling capture. Buffer overflow is explicitly possible if userspace reads too slowly, producing `-ENOBUFS` and a one-time error log.
- Study notes: the code distinguishes “configured source string” from “opened streaming session”. The CRC data path is intentionally simple: fixed-format ASCII lines with optional frame counter and a driver-defined number of CRC words.
