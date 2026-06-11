# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_mode.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_mode.c`
- Purpose: core AST KMS implementation: primary plane, CRTC programming, gamma/palette loading, mode validation, damage-based VRAM updates, and mode-config assembly.
- Important symbols: `ast_plane_init()`, `ast_primary_plane_*` helpers, `ast_crtc_helper_*`, register programming helpers (`ast_set_std_reg`, `ast_set_crtc_reg`, `ast_set_dclk_reg`, `ast_set_start_address_crt1`), and `ast_mode_config_init()`.
- Dependencies/integration: ties together AST quirks, VBIOS tables (`ast_tables.h`, `ast_vbios.h`), shmem shadow-plane helpers, cursor plane init, and output init selected by `ast->tx_chip`.
- Risks: runtime scanout uses shadow-buffer copies into VRAM; correctness depends on pitch/offset limits and damage handling. Several hardware workarounds are keyed off quirk flags and VBIOS mode flags, so generation mismatches can surface as timing bugs rather than obvious failures.
- Study notes: gamma LUT doubles as palette in `DRM_FORMAT_C8`, and primary plane format changes force a color-management reload. `ast_mode_config_helper_atomic_commit_tail()` serializes the entire commit tail with `modeset_lock` to avoid register races with connector mode probing.
