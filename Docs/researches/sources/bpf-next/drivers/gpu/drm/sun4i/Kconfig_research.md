# Research: sources/bpf-next/drivers/gpu/drm/sun4i/Kconfig

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/Kconfig`
- Purpose: Kconfig menu for Allwinner sun4i/sun6i/sun8i DRM components.
- Important symbols/config: umbrella `CONFIG_DRM_SUN4I` plus subdrivers `DRM_SUN4I_HDMI`, `DRM_SUN4I_HDMI_CEC`, `DRM_SUN4I_BACKEND`, `DRM_SUN6I_DSI`, `DRM_SUN8I_DW_HDMI`, `DRM_SUN8I_MIXER`, `DRM_SUN8I_TCON_TOP`.
- Dependencies: `DRM`, `COMMON_CLK`, `ARCH_SUNXI || COMPILE_TEST`; suboptions select helper frameworks like `DRM_MIPI_DSI`, `PHY_SUN6I_MIPI_DPHY`, `CEC_CORE`, `DRM_DW_HDMI`.
- Integration role: describes a modular display-engine family where the top-level DRM driver binds multiple components depending on SoC generation and enabled features.
- Risks: several subdrivers default to `DRM_SUN4I`, so enabling the top-level option implicitly expands build surface substantially.
- Study notes: the menu structure mirrors the component graph seen in source: backend/frontend/TCON core plus optional HDMI, DSI, DE2 mixer, and TCON TOP.
