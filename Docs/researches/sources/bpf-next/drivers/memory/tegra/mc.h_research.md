# Research: sources/bpf-next/drivers/memory/tegra/mc.h

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/mc.h`
Purpose: common MC register definitions, inline accessors, exported declarations, and internal helper constants for the Tegra memory-controller subsystem.

Important symbols/configuration:
- Register offsets and interrupt/status bit definitions used by `mc.c` and SoC files.
- Inline accessors `mc_readl/writel` and channel-aware `mc_ch_readl/writel`.
- ICC internal node IDs: `TEGRA_ICC_MC`, `TEGRA_ICC_EMC`, `TEGRA_ICC_EMEM`.
- Extern declarations for per-SoC `tegra_mc_soc` descriptors and ops tables.

Dependencies/integration:
- Bridges Linux basics (`bits.h`, `io.h`) with public Tegra MC types from `<soc/tegra/mc.h>`.
- Used by both MC core and EMC/SoC-specific sources.

Risks:
- Some helper accessors silently return/do nothing if channel register bases are absent; callers must know whether channelized MC access is valid.
- High-address error decoding has multiple SoC-specific schemes encoded by masks/shifts; misuse gives wrong fault addresses.

Study notes:
- This header is the shared vocabulary for the Tegra memory stack.
- Reading it first makes the SoC tables in `tegra114.c` and transition logic in `tegra124-emc.c` easier to parse.
