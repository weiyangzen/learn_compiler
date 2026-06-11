# Research: sources/bpf-next/drivers/gpu/drm/tegra/dc.h

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dc.h`
Purpose: shared DC interface/header exposing controller state structs, SoC capability description, register accessors, window description, public helpers, and a large register/bitfield map.

Important symbols/configuration:
- Core structs: `tegra_dc_state`, `tegra_dc_stats`, `tegra_windowgroup_soc`, `tegra_dc_soc_info`, `tegra_dc`, `tegra_dc_window`.
- Public helpers: `tegra_dc_commit()`, `tegra_dc_state_setup_clock()`, `tegra_crtc_atomic_post_commit()`, RGB output entry points.
- Accessors: `tegra_dc_writel()`, `tegra_dc_readl()` with trace hooks.
- Capability flags in `tegra_dc_soc_info` drive almost all branching in `dc.c`.
- Extensive register definitions for DC command, display, blending, window, cursor, nvdisplay windowgroup/scaler state.

Dependencies:
- Linux `host1x`, DRM CRTC types, and local `drm.h`.

Integration role:
- Defines the ABI between `dc.c` and the rest of Tegra DRM, especially outputs and any code that programs clocks or inspects DC objects.
- Encodes the hardware register contract for both legacy DC and newer heads.

Risks:
- Register namespace mixes legacy and later-generation definitions in one header; misuse across SoCs is easy.
- Some macros include comments about Tegra186 width differences or special semantics; callers must honor those limits.
- Trace-wrapped MMIO helpers mean all direct access should go through these in visible code.

Study notes:
- `tegra_dc_soc_info` is the key map for understanding per-generation behavior.
- `TEGRA_DC_LEGACY_PLANES_NUM` explains why some bandwidth code caps at 7 bits even though typical legacy usage is 3 windows plus cursor.
