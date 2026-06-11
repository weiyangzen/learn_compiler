# Research: sources/bpf-next/sound/soc/ti/davinci-mcasp.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/davinci-mcasp.c`
- Purpose: Large, feature-rich CPU DAI driver for TI McASP supporting IIS/TDM and DIT/SPDIF modes, multiple serializers, multiple DMA engines, runtime PM save/restore, and optional GPIO-chip exposure for unused pins.
- Important symbols: `struct davinci_mcasp` tracks format, TDM slot config, serializer directions, DMA data, clocks, IRQ masks, FIFO settings, and runtime constraints. Core flows are `davinci_mcasp_set_dai_fmt()`, `davinci_mcasp_set_sysclk()`, `davinci_mcasp_set_clkdiv()`, `davinci_mcasp_set_tdm_slot()`, `davinci_mcasp_hw_params()`, and start/stop helpers that manipulate `GBLCTL*`, FIFOs, IRQ enable, and pin directions.
- Dependencies: ASoC DAI/DMAengine APIs, runtime PM, DT parsing, EDMA/SDMA/UDMA registration helpers, GPIO chip support, McASP platform data / register definitions from `davinci-mcasp.h`.
- Integration role: Central TI CPU DAI for modern DaVinci/AM33xx/DRA7/OMAP McASP. Probe parses DT/platform data, configures serializers and DMA addresses, picks DMA backend dynamically by inspecting the DMA controller compatible, registers one DAI instance selected by `op_mode`, and can fall back to GPIO-only behavior if audio DT properties are missing.
- Risks: very stateful and format-sensitive; many static constraints depend on serializer counts, TDM masks, async/sync mode, and whether another stream is already active. Static DAI array exposes `.0` for IIS and `.1` for DIT, but probe only registers one entry chosen by `op_mode`. Runtime PM save/restore assumes listed register context is sufficient.
- Study notes: notable advanced behavior includes implicit BCLK-divider calculation with PPM error reporting, per-stream hardware rules for rate/format/channel constraints, AFIFO burst tuning based on serializers, and optional GPIO-controller mode on unused McASP pins. In sync mode, capture can depend on TX clocks/frame generation.
