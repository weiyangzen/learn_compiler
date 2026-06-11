# Research: sources/bpf-next/sound/soc/codecs/max98373-sdw.c

Source group: `group-004293-aadc6f932fbd`
Grouped report: `Docs/researches/groups/group-004293-aadc6f932fbd_research.md`

## `sources/bpf-next/sound/soc/codecs/max98373-sdw.c`
Purpose: SoundWire transport/bus-facing driver for MAX98373. It builds the SDW regmap, describes SDW source/sink ports, initializes the device after attach, and bridges ASoC DAI operations onto SoundWire stream setup.

Important symbols/configuration:
- `max98373_sdw_cache_reg` selects feedback/readback registers cached across suspend so userspace can still read plausible values while the codec is powered down.
- `max98373_reg`, `max98373_readable_register()`, `max98373_volatile_reg()`, and `max98373_sdw_regmap` define the 32-bit-address/8-bit-value SoundWire regmap and cache policy.
- PM flow is centered on `max98373_suspend()`/`max98373_resume()`, with `first_hw_init`, `hw_init`, and `slave->unattach_request` gating re-sync and attach-time recovery.
- `max98373_read_prop()` exposes one SDW sink port (`DP1`) and one source port (`DP3`), both with simple channel prepare state machines.

Dependencies/integration:
- Depends on common codec logic and state in `max98373.c`/`max98373.h`, especially `max98373_reset()`, `max98373_slot_config()`, and exported component driver `soc_codec_dev_max98373_sdw`.
- Uses SoundWire core APIs (`sdw_stream_add_slave`, `snd_sdw_params_to_config`, `devm_regmap_init_sdw`) and ALSA SoC DAI hooks.
- Device match tables support OF, ACPI, and SDW enumeration.

Integration role:
- `max98373_io_init()` performs the actual SDW-mode programming: audio interface mode, ADC enable, SW clock, sample rate defaults, slot routing, mono mix, DC blockers, interleave option, speaker enable, and BDE/limiter enable.
- `max98373_sdw_dai_hw_params()` maps ALSA params to SDW stream/port configs and mirrors channel width/rate into codec registers.
- `max98373_update_status()` only runs hardware init when the slave transitions to `SDW_SLAVE_ATTACHED`.

Risks:
- `max98373_sdw_set_tdm_slot()` records `rx_mask`/`slot` but ignores `slot_width`; correctness relies on later `hw_params` programming.
- Clock setup falls back silently to register value `0x5` when unsupported, after only logging an error.
- Resume path depends on SoundWire attach completion timing and can fail hard on timeout.

Study notes:
- Compare `max98373_io_init()` against `max98373_probe()` in the common file: much of the default programming is duplicated, but the SDW path adds bus-specific sequencing and runtime PM handling.
- Capture path is hardcoded to IV feedback on port 3 with `ch_count = 2`.
