# Research: sources/bpf-next/sound/soc/fsl/fsl_xcvr.h

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_xcvr.h`
- Purpose: pure register-definition header for the NXP XCVR ALSA SoC DAI driver; encodes modes (`SPDIF/ARC/eARC`), MMIO offsets, FIFO sizing, interrupt bits, PHY/PLL control, channel-status fields, and GP PLL register maps.
- Important symbols: `FSL_XCVR_EXT_CTRL_*` reset/DMA/FIFO watermark helpers, `FSL_XCVR_IRQ_*` interrupt sources and `FSL_XCVR_IRQ_EARC_ALL` aggregate mask, RX/TX datapath control bitfields, PHY/PLL register offsets, and channel-status sample-rate/channel-count encodings.
- Dependencies/integration: relies on kernel bit helpers like `BIT()` and `GENMASK()`; intended to be consumed by implementation files that program the XCVR block and its PHY/PLL sub-blocks.
- Risks/study notes: this file is ABI-critical for MMIO programming; mistakes in shift/mask macros would silently misprogram hardware. There are many parallel register namespaces (`*_SET/CLR/TOG`, RX vs TX, core vs PHY vs GP PLL), so call sites need careful bank selection.
