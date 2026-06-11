# Research: sources/bpf-next/drivers/memory/tegra/tegra264-bwmgr.h

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra264-bwmgr.h`
- Purpose: symbolic BPMP bandwidth-manager client IDs for Tegra264.
- Important symbols: `TEGRA264_BWMGR_*` constants enumerate firmware-facing bandwidth clients for ICC primary/debug, CPU clusters, display, VI, APE, GPU, PCIe, SDMMC, media engines, and other accelerators.
- Dependencies: none besides inclusion by Tegra264 MC code.
- Integration role: `tegra264.c` uses these constants as `bpmp_id` values when constructing `mrq_bwmgr_int_request` messages.
- Risks: these numbers are firmware ABI, so renumbering would break BPMP coordination even though the header itself is simple.
- Study notes: this header decouples device-tree memory client IDs from bandwidth-manager IDs; that separation matters when reading `tegra264_mc_clients[]`.
