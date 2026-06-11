# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.h`
- Purpose: CRTC object/state definitions for the DU DRM driver.
- Important symbols/configuration: `struct rcar_du_crtc` bundles clocks, MMIO offset, page-flip/vblank synchronization primitives, optional CMM/VSP associations, and writeback connector; `struct rcar_du_crtc_state` adds CRC source config and output routing bits on top of `drm_crtc_state`.
- Dependencies/integration: shared by CRTC, KMS, group, and writeback code.
- Risks: several runtime invariants are implicit rather than encoded, such as `cmm` existing only when the matching CMM device/link was discovered.
- Study notes: use this header to understand cross-file ownership and where per-CRTC transient state lives.
