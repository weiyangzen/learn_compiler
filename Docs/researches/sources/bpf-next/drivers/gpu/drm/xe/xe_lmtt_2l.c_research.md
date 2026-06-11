# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_2l.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_2l.c`
- Purpose: defines the two-level LMTT layout and encoding rules for older platforms.
- Key symbols: `lmtt_2l_*` helpers and exported `lmtt_2l_ops`; `LMTT_2L_HAW` is 35 or 37 bits depending on `CONFIG_DRM_XE_LMTT_2L_128GB`.
- Dependencies/configuration: compile-time sizing uses `BUILD_BUG_ON`, `ilog2`, alignment macros, and bitfield encoders.
- Integration role: provides the `xe_lmtt_ops` implementation chosen by `xe_lmtt_init()` on pre-1260 hardware.
- Risks/study notes: the whole format assumes 2 MiB leaf pages and 64 KiB directory alignment; any register/spec drift would break address encoding globally.
