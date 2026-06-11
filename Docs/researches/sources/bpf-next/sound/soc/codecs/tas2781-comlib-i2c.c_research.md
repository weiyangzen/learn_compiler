# Research: sources/bpf-next/sound/soc/codecs/tas2781-comlib-i2c.c

Source group: `group-004321-683f689c21d5`
Grouped report: `Docs/researches/groups/group-004321-683f689c21d5_research.md`

## `sources/bpf-next/sound/soc/codecs/tas2781-comlib-i2c.c`
- Purpose: common I2C transport/helpers for TAS2563/TAS2781 multi-device drivers, including shared-regmap address switching, register helpers, firmware request bootstrap, reset, and generic volume put/get helpers.
- Key symbols: `tasdevice_change_chn_book()`, `tasdev_chn_switch()`, `tasdevice_dev_update_bits()`, `tasdevice_init()`, `tascodec_init()`, and exported mixer helpers such as `tasdevice_amp_putvol()` / `tasdevice_digital_putvol()`.
- Dependencies: I2C, regmap with page-window configuration, GPIO reset, CRC8 setup, firmware async loading, `struct tasdevice_priv` from `<sound/tas2781.h>`.
- Integration role: exported GPL symbols for higher-level TAS2781 HDA/ASoC drivers; it centralizes bus/register access and initialization.
- Risks: channel switching mutates `i2c_client->addr` at runtime and relies on a shared regmap plus explicit page reset; concurrency must be externally serialized. The volume put helpers return `0` when every device write failed and `1` otherwise, which hides real write errors from the usual ALSA “negative errno on failure” convention.
- Study notes: this file is transport glue, not policy. The interesting pattern is “one regmap, many device addresses,” with book/page tracking kept per channel.
