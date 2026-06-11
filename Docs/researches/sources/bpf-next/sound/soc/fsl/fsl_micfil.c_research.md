# Research: sources/bpf-next/sound/soc/fsl/fsl_micfil.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_micfil.c`
- Purpose: ASoC capture driver for NXP MICFIL PDM microphone hardware, including decimation-quality control, DMA setup, runtime clocking, and optional hardware voice activity detection.
- Important symbols/config: per-SoC capability tables `fsl_micfil_*`; user controls for quality/range/DC remover/HWVAD; `fsl_micfil_hw_params()` computes root clock, divider, CIC OSR, DSD bypass, and DMA burst behavior; HWVAD configuration is split between energy/envelope mode helpers and IRQ handlers.
- Dependencies/integration: relies on regmap, runtime PM, PLL helper functions from `fsl_utils.h`, DMAengine PCM registration, and four IRQ lines (data, error, HWVAD event, HWVAD error). DT drives compatible-specific features, dataline mask, and clock availability.
- Risks/study notes: probe mutates the global static `fsl_micfil_dai.capture.formats`, so instance-specific format differences can leak across devices; many controls cache state in `struct fsl_micfil` and only partially mirror hardware state; `imx943` uses an alternate regmap/default table with `fifo_offset = -4`, which is easy to miss when tracing FIFO addresses.
