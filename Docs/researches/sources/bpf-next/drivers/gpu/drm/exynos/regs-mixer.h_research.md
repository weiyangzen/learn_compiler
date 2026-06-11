# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-mixer.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-mixer.h`
- Purpose: register/bitfield header for the Exynos Mixer graphics compositor.
- Important symbols: register offsets for status/config/layer setup/background/CSC, per-graphic-window parameterized macros, shadow register mirrors, and layer/blending masks such as `MXR_GRP_CFG_*`, `MXR_LAYER_CFG_*`, and `MXR_CFG_*`.
- Integration role: used by `exynos_mixer.c` to program graphics windows, layer priority, blending, RGB output mode, scan mode, and sync behavior.
- Risks/study notes: `MXR_MASK`/`MXR_MASK_VAL` make the header flexible but opaque; callers must know which windows are graphics vs video and which bits vary by mixer version.
