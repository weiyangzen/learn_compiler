# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_overlay.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_overlay.c`
- Purpose: Implements the VD1 overlay plane for video/YUV content, including linear formats and Amlogic FBC-compressed YUV420 variants, plus scaler state derivation.
- Key symbols/config: `struct meson_overlay`, `meson_overlay_atomic_check()`, large `meson_overlay_setup_scaler_params()`, `meson_overlay_atomic_update()/disable()`, supported format/modifier lists, and plane creation.
- Dependencies/integration: Writes into `priv->viu` shadow state used by lower-level VIU/VPP programming; uses DMA GEM helpers to fetch plane addresses, Meson compatibility checks, and many VD/AFBC/VPP register field macros. Advertises itself as an always-back overlay with zpos 0.
- Risks/study notes: The scaler math is dense and sensitive to cropping, interlace, and AFBC block alignment; there are suspicious axis mixups (`vd_* += crop_left`, `hd_* += crop_top`) worth reviewing carefully. AFBC support here is Amlogic FBC, distinct from ARM AFBC used by OSD planes. State updates occur under `event_lock`, so understanding when shadow registers are committed elsewhere is important.
