# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/Kconfig

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/Kconfig`
- Purpose: defines `CONFIG_DRM_VERISILICON_DC`, the top-level build option for the Verisilicon DC-series DRM driver.
- Important configuration: depends on `DRM && COMMON_CLK` and `RISCV || COMPILE_TEST`; selects bridge connector, client selection, display/GEM DMA/KMS helpers, MMIO regmap, and videomode helpers.
- Integration role: this is the feature gate that pulls in the Verisilicon driver stack and its helper dependencies.
- Risks/study notes: dependency set implies a DMA-backed, bridge-oriented KMS driver; no optional subfeatures are exposed yet, so all runtime capability variation is handled in code rather than Kconfig.
