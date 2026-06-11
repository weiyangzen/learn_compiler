# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.h`
- Purpose: Declares the AFBC decoder operation table used by plane code and the fixed internal output address used by G12A decode-to-memory flow.
- Key symbols/config: `MESON_G12A_AFBCD_OUT_ADDR`, `struct meson_afbcd_ops`, and exported ops instances for GXM/G12A.
- Dependencies/integration: Central contract between AFBCD implementations and primary plane code.
- Risks/study notes: The ops contract is intentionally low-level; callers must set `priv->afbcd.modifier/format` and OSD geometry before invoking setup.
