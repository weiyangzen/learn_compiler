# Research: sources/bpf-next/sound/soc/dwc/local.h

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/dwc/local.h`
Purpose: Shared private header for the DesignWare I2S driver family.

Important symbols/configuration: Defines register offsets, bit fields, component-parameter extraction macros, DMA register constants, channel limits, and `struct dw_i2s_dev`. The private struct combines MMIO/clock/reset handles, capability/quirk flags, DMA and PIO transfer state, TDM state, runtime audio clock config, and RCU-protected substream pointers. It also defines the `union dw_i2s_snd_dma_data` abstraction that lets the same driver support platform-data DMA descriptors and dmaengine DAI DMA data.

Dependencies/integration: Included by both `dwc-i2s.c` and `dwc-pcm.c`. Conditional stubs around `CONFIG_SND_DESIGNWARE_PCM` let the core compile without the PIO helper object.

Risks: The header encodes hardware ABI directly; any mistake in bitfield macros or register offsets affects multiple runtime paths. `dw_i2s_dev` mixes platform-specific and generic state, so new SoC quirks can easily accumulate here.

Study notes: This is the key reference for understanding how probe-time component-parameter registers are decoded and how PIO/DMA/TDM state is shared between the two C files.
