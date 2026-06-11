# Research: sources/bpf-next/sound/soc/renesas/rcar/msiof.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/msiof.c`
- Purpose: separate Gen4 MSIOF-as-I2S ASoC driver, not part of `rsnd`; provides a simpler DMAengine-backed stereo interface using MSIOF in clock-consumer mode only.
- Important symbols/config: top-of-file notes are critical design constraints: no provider mode, no 24-bit format, use reset controller instead of TXRST/RXRST, configure both TX/RX registers together, expect unavoidable FSERR noise. `msiof_hw_start/stop()` sequence reset, DMA trigger, register programming, interrupt enable, and engine enable; DAI only exposes `I2S`/`LEFT_J`, `NB_NF`, stereo, 16/32-bit formats.
- Dependencies/integration/risks: depends on `sh_msiof.h` register definitions, dmaengine PCM, OF graph presence as “sound mode” detection, IRQ handling, and runtime PM. Main risks are explicitly documented hardware quirks: R/L inversion on capture, residual FSERRs, format limitations, and complexity from shared TX/RX register programming.
