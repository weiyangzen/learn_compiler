# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-btcvsd.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-btcvsd.c`
Purpose: standalone ALSA component for MediaTek Bluetooth SCO CVSD/mSBC audio over shared BT SRAM/mailbox hardware.

Important symbols/configuration: `struct mtk_btcvsd_snd` and `struct mtk_btcvsd_snd_stream` hold TX/RX state; the IRQ handler moves packetized data between BT SRAM and software ring buffers; `mtk_btcvsd_snd_read()/write()` implement copy-based PCM transfer; controls expose band selection, loopback, mute, IRQ/timeout state, and timestamp data. The component registers PCM callbacks directly without DAIs.

Dependencies/integration: depends on syscon/regmap for infra interrupt masking, two MMIO regions from DT, a dedicated IRQ, and ASoC component callbacks. This is separate from the normal AFE memif path and behaves more like a protocol endpoint than a generic PCM DMA engine.

Risks/study notes: heavy statefulness and packet accounting mean underrun/overflow handling is complex; the driver uses waits on BT IRQ cadence and internal packet counters rather than normal DMA positions. It directly uses `copy_to_user`/`copy_from_iter` style flow in PCM copy ops. Several paths log warnings instead of failing hard, so misbehavior may surface as glitches rather than probe errors.
