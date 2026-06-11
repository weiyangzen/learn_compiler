# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_drv.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_drv.h`
Purpose: shared private structures, constants, and LCD MMIO helpers for the KMB driver. Important symbols: width/height/refresh limits, `struct kmb_drm_private`, `to_kmb()`/`crtc_to_kmb_priv()`, and raw LCD read/write/bitmask helpers. Integration role: central state shared by CRTC, plane, and main driver code. Risks/study notes: several min/max macros are identical to max values (`KMB_MIN_WIDTH`, `KMB_CRTC_MIN_WIDTH`, etc.), which may be intentional for fixed-mode hardware but reads oddly and affects validation semantics.
