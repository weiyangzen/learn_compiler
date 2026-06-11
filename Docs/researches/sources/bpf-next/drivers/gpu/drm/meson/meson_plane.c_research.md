# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_plane.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_plane.c`
- Purpose: Implements the primary OSD plane, including linear RGB formats and optional ARM AFBC decode path on GXM/G12A, plus OSD scaler programming.
- Key symbols/config: `struct meson_plane`, atomic check/update/disable, AFBC modifier validation, `meson_g12a_afbcd_line_stride()`, supported format lists, SoC-specific modifier tables, and plane creation.
- Dependencies/integration: Depends on `priv->afbcd.ops` from `meson_osd_afbcd.c`, VIU shadow state in `priv->viu`, GEM DMA helpers, and compatibility checks for `GXBB/GXL/GXM/G12A`. It drives AFBC enablement by setting `priv->viu.osd1_afbcd` and AFBCD metadata before lower layers program registers.
- Risks/study notes: Scaling policy only allows upscaling up to 5x and otherwise no downscaling on the primary plane. AFBC modifier acceptance is strict and SoC dependent. Much of the function is state staging rather than immediate MMIO, so study should continue into the commit path that flushes `priv->viu` fields to hardware.
