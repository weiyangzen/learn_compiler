# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.h`
- Purpose: exports writeback init/setup/completion hooks with Kconfig-controlled stubs.
- Important symbols: `rcar_du_writeback_init()`, `rcar_du_writeback_setup()`, `rcar_du_writeback_complete()`.
- Dependencies/configuration: enabled by `CONFIG_DRM_RCAR_WRITEBACK`; otherwise callers see inline no-ops or `-ENXIO`.
- Integration role: narrow interface from DU CRTC/VSP code into optional writeback support.
- Risks: the header forward-declares `struct vsp1_du_atomic_pipe_config` but the API actually uses `struct vsp1_du_writeback_config` in the implementation path, so readers should track the real call sites.
- Study notes: most semantics live in the `.c`; this file mainly preserves compile-time optionality.
