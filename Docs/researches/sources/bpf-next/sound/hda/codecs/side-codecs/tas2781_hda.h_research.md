# Research: sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.h

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.h`
Purpose: shared declarations/macros for TAS2781-family HDA code.

Important symbols/configuration:
- Defines `TASDEV_UEFI_CALI_REG_ADDR_FLG` and `TASDEV_CALIB_N`.
- Defines two ALSA control-constructor macros for `SNDRV_CTL_ELEM_IFACE_CARD` controls:
  - `ACARD_SINGLE_RANGE_EXT_TLV`
  - `ACARD_SINGLE_BOOL_EXT`
- `enum device_catlog_id` selects calibration GUID bucket.
- `struct tas2781_hda` stores `dev`, `priv`, three top-level kcontrol pointers, platform category, and binding-private state.
- Declares shared EFI GUID array and exported calibration/control helper functions.

Dependencies/integration:
- Included by both TAS I2C and SPI bindings.

Risks/study notes:
- The control-constructor macros embed temporary `struct soc_mixer_control` objects via compound literals; callers rely on ALSA using `private_value` as a stable pointer-sized payload.
