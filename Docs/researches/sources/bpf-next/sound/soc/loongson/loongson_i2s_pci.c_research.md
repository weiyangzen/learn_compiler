# Research: sources/bpf-next/sound/soc/loongson/loongson_i2s_pci.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_i2s_pci.c`
Purpose: PCI wrapper for the Loongson I2S controller, pairing the shared CPU DAI with the custom descriptor-based DMA component.

Important symbols/configuration: regmap access policies `loongson_i2s_wr_reg()/rd_reg()/volatile_reg()`, `loongson_i2s_regmap_config`, and `loongson_i2s_pci_probe()`. Probe maps BAR0, initializes `struct loongson_i2s`, sets up TX/RX DMA order registers and IRQs from firmware names `"tx"`/`"rx"`, reads `clock-frequency`, optionally resets rev 1 hardware, and registers `loongson_i2s_component` with `loongson_i2s_dai`.

Dependencies/integration: depends on PCI, the shared I2S core, and the custom DMA component from `loongson_dma.c`. The device ID is `PCI_VENDOR_ID_LOONGSON, 0x7a27`.

Risks/study notes: it enables a 64-bit DMA mask unconditionally and does not check the return value. The regmap marks config/control/data registers volatile, so suspend/resume relies on the shared regcache flow to restore them. No explicit runtime PM is present beyond sleep ops.
