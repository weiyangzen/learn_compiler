# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.h`
Thin declaration header exporting `vdec_hevc_ops` and including the shared `vdec.h` types. Its role is to let platform tables bind VP9/HEVC-capable formats to the HEVC engine implementation. Study note: no local policy here; all behavior lives in `vdec_hevc.c`.
