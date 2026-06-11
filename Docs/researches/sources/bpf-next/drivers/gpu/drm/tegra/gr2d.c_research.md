# Research: sources/bpf-next/drivers/gpu/drm/tegra/gr2d.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gr2d.c`
- Purpose: host1x/DRM client driver for the 2D engine, including channel/syncpoint setup, runtime PM/reset/clock handling, and firewall address-register metadata.
- Important symbols: `gr2d_init()/exit()`, `gr2d_open_channel()`, `gr2d_is_addr_reg()`, `gr2d_is_valid_class()`, runtime PM callbacks, `gr2d_addr_regs[]`, SoC match/config tables.
- Dependencies/integration: registers as a `tegra_drm_client`, submits through `tegra_drm_submit`, uses host1x channel and syncpoint infrastructure, optional IOMMU attach, and reset/clock APIs.
- Risks/study notes: address validation bitmap is the engine-specific input to `firewall.c`; missing registers there would permit invalid commands or reject valid ones. Runtime suspend intentionally avoids asserting the main GR2D reset to prevent host1x command processor hangs; that comment is important hardware context.
