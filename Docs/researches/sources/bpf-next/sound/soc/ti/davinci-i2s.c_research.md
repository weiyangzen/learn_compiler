# Research: sources/bpf-next/sound/soc/ti/davinci-i2s.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/davinci-i2s.c`
- Purpose: CPU DAI driver for the DaVinci ASP block, exposed as an I2S/DSP/TDM interface even though the hardware naming overlaps with “McBSP”.
- Important symbols: `davinci_i2s_set_dai_fmt()` programs SPCR/PCR/SRGR for clocking, polarity, and supported formats (`I2S` via DSP_A-style workaround, `DSP_A`, `DSP_B`); `davinci_i2s_set_tdm_slot()` requires TX/RX masks to enable all slots; `davinci_i2s_hw_params()` computes frame/clock setup, supports channel-combine optimization, and configures XCR/RCR; trigger/prepare/start/stop control XRST/RRST/FRST/GRST sequencing.
- Dependencies: memory-mapped register access, clocks, EDMA PCM backend, ASoC DAI/DMAengine APIs, DT properties `ti,T1-framing-tx` / `ti,T1-framing-rx`.
- Integration role: Registers one CPU DAI named `davinci-i2s`/`davinci-mcbsp`-style component and an EDMA PCM platform; machine drivers like `davinci-evm.c` connect to it.
- Risks: true I2S is not fully supported and relies on contiguous data/codec behavior; many format/clock combinations reject TDM; some diagnostics still use `printk()`/`pr_debug()` rather than structured device logging.
- Study notes: probe supports legacy DMA resource numbers or OF `tx`/`rx` channel names; `ext_clk` can be used as sample-rate-generator source. Playback prepare deliberately toggles reset to clear possible `XSYNCERR`.
