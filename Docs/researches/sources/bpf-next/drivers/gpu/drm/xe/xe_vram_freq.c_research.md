# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vram_freq.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vram_freq.c`
Purpose: exposes per-tile VRAM frequency fuse points through sysfs on PVC platforms.

Important symbols/configuration: `xe_vram_freq_sysfs_init()`, `max_freq_show()`, `min_freq_show()`, sysfs group `"memory/freq0"`, and PCODE mailbox commands `PCODE_MBOX_FC_SC_READ_FUSED_P0/PN` for the HBM domain.

Dependencies: tile sysfs hierarchy, PCODE read helpers, platform gating via `xe->info.platform == XE_PVC`, and Linux sysfs/devm helpers.

Integration role: read-only telemetry/configuration surface for userspace inspection; it does not tune frequency, only reports fused min/max values.

Risks: PCODE reads can fail, and sysfs lifetime is tied to the tile kobject plus devm cleanup. The values are fuse points, not dynamic policy or current operating point; consumers must not misinterpret them.

Study notes: simple file. The key detail is that reported units are converted from 50 MHz steps to MHz before being emitted.
