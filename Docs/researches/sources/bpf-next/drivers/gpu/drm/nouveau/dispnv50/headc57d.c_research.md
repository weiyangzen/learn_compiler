# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc57d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc57d.c`
- Purpose: Turing/Ampere-style head backend with display-id support, revised OLUT storage format, and updated output-resource/procamp handling.
- Important symbols: `headc57d_display_id()` writes a raw register via `PUSH_NVSQ`; `headc57d_olut()` always configures direct10 + interpolation with a VSS header and custom loaders for 256-entry vs full-resolution LUTs; `headc57d_mode()` sets head usage bounds with `OLUT_ALLOWED`/scaler taps. Integration role: paired with `corec57d` and MST/display-id paths in `disp.c`. Risk/study note: raw register writes and the custom VSS-packed LUT format are the main ABI-sensitive areas.
