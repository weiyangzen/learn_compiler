# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.c`
- Purpose: AFBC decoder backend implementations for OSD planes, with one path for Amlogic’s GXM decoder and one for the ARM Mali AFBC decoder on G12A.
- Key symbols/config: SoC-specific helpers for supported format checks, pixel format translation, reset/init/enable/disable/setup, and exported ops tables `meson_afbcd_gxm_ops` / `meson_afbcd_g12a_ops`.
- Dependencies/integration: Consumed by `meson_plane.c` through `priv->afbcd.ops`; uses many AFBC/MAFBC register definitions from `meson_registers.h` and RDMA helpers on G12A. G12A setup writes header/output buffer addresses, geometry, and stride into surface-0 registers.
- Risks/study notes: Format support is intentionally narrow; several comments say “TOFIX” for missing formats. GXM path contains undocumented magic (`0xe4 << 24` in `CHROMA_PTR`). G12A depends on RDMA replay for synchronized swaps, so ordering with plane enable/disable matters.
