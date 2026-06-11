# Research: sources/bpf-next/sound/soc/codecs/tlv320dac33.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320dac33.c`
- Purpose: monolithic I2C + ASoC driver for TLV320DAC33, including local register cache, power sequencing, FIFO-mode playback engine, IRQ/workqueue handling, and delay estimation.
- Important symbols: `struct tlv320dac33_priv`, FIFO state/mode enums, `dac33_prepare_chip()`, `dac33_calculate_times()`, `dac33_pcm_trigger()`, `dac33_dai_delay()`, `dac33_hard_power()`, `dac33_soc_probe()`, `dac33_i2c_probe()`.
- Dependencies/integration: uses raw I2C transfers instead of regmap; component `.read`/`.write` are cache-backed; depends on bulk regulators, optional reset GPIO, optional IRQ for FIFO modes, and ASoC DAPM events to kick playback preparation.
- Risks: power code treats `gpiod_set_value()` as if it returned an error code; FIFO-mode controls only appear when IRQ registration succeeds, so behavior changes materially with board wiring; only 44.1/48 kHz and 16/32-bit PCM are accepted; initialization order is strict by comment and therefore fragile to refactoring.
- Study notes: the driver models FIFO modes as a small state machine (`PREFILL`, `PLAYBACK`, `FLUSH`) serviced by IRQ timestamps plus a workqueue; bypass mode avoids most of that logic.
