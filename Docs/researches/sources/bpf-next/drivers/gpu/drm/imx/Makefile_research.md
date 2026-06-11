# Research: sources/bpf-next/drivers/gpu/drm/imx/Makefile

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/Makefile`
- Purpose: top-level build selection for i.MX DRM subdirectories.
- Important symbols: `obj-$(CONFIG_...) += .../` lines for `dc`, `dcss`, `ipuv3`, `lcdc`.
- Dependencies: Kbuild config symbols.
- Integration role: includes each subdriver’s objects only when the corresponding config is enabled.
- Risks: build coverage follows config symbols exactly; no fallback objects.
- Study notes: `dc/` and `dcss/` are separate display-controller implementations.
