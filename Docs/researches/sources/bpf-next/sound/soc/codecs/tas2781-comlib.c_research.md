# Research: sources/bpf-next/sound/soc/codecs/tas2781-comlib.c

Source group: `group-004321-683f689c21d5`
Grouped report: `Docs/researches/groups/group-004321-683f689c21d5_research.md`

## `sources/bpf-next/sound/soc/codecs/tas2781-comlib.c`
- Purpose: common non-bus-specific helpers for TAS2781-family firmware/device access and teardown.
- Key symbols: exported `tasdevice_dev_read()`, `tasdevice_dev_bulk_read()`, `tasdevice_dev_write()`, `tasdevice_dev_bulk_write()`, plus cleanup helpers `tasdevice_dsp_remove()` and `tasdevice_remove()`.
- Dependencies: regmap access delegated through `tasdevice_priv->change_chn_book`, kernel memory allocation/free, firmware/container structs from `<sound/tas2781.h>`.
- Integration role: shared library layer used by the I2C common code and firmware parser/loader.
- Risks: `tasdevice_dev_bulk_read()` logs invalid channel numbers but does not set `ret = -EINVAL` in the visible error branch, so callers can receive a false-success `0`. Cleanup paths are split across several functions and assume callers pair them correctly.
- Study notes: most of the file is exported primitives plus recursive freeing of parsed firmware structures.
