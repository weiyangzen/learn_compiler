# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.h`
- Purpose: Register map and bit definitions for the Meson HDMI TOP block, separate from the DW HDMI core.
- Key symbols/config: SW reset, clock control, HPD filter, interrupt mask/status/clear bits, TMDS pattern registers, BIST control, status register `HDMITX_TOP_STAT0`, and helper interrupt bit macros like `HDMITX_TOP_INTR_HPD_RISE`.
- Dependencies/integration: Included by `meson_dw_hdmi.c`; constants directly drive HPD setup, PHY/TMDS pattern loading, reset, and interrupt ack/unmask paths.
- Risks/study notes: Comments document G12A-only bit semantics and reserved-bit defaults; callers must preserve undocumented/reserved bits correctly. This file is the authoritative reference for TOP offsets used by both indirect and direct MMIO access paths.
