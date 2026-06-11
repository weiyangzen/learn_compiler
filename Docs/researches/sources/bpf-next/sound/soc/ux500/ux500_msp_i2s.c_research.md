# Research: sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.c`
- Purpose: low-level MSP hardware programming for protocol descriptors, bit-clock generation, multichannel setup, FIFO flushing, open/close, and trigger control.
- Important symbols: static `prot_descs[]` provide default I2S/PCM/companded PCM descriptors; `configure_protocol()`, `setup_bitclk()`, and `configure_multichannel()` translate `ux500_msp_config` into register writes; `ux500_msp_i2s_open()` validates direction/busy state, programs GCR, enables MSP, and flushes FIFOs; `ux500_msp_i2s_close()` tears everything down and zeroes registers when both directions are idle.
- Dependencies/integration: driven exclusively via `ux500_msp_dai.c`; uses raw `readl/writel` against registers/macros from `ux500_msp_i2s.h`.
- Risks: `disable_msp()` sets `disable_rx = dir & MSP_DIR_TX`, which looks like a likely bug because RX-disable tests TX bit; `enable_msp()` ignores negative return from `configure_protocol()` and `setup_bitclk()` because callers do not check it directly here.
- Study notes: the code distinguishes “default protocol descriptor” versus fully custom descriptor. Understanding `ux500_msp_config` is enough to follow most register writes.
