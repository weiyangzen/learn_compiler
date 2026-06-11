# Research: sources/bpf-next/sound/soc/amd/raven/acp3x-i2s.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/raven/acp3x-i2s.c`
- Purpose: CPU DAI driver for Raven ACP3x I2S/TDM interfaces, configuring sample format, TDM framing, and stream enable bits for SP/BT instances.
- Important symbols/config: `acp3x_i2s_set_fmt()`, `acp3x_i2s_set_tdm_slot()`, `acp3x_i2s_hwparams()`, `acp3x_i2s_trigger()`, DAI caps up to 8 playback channels and 2 capture channels.
- Dependencies/integration: depends on `struct i2s_dev_data` from `acp3x.h`, register offsets from `chip_offset_byte.h`, and platform info from the machine/card drvdata to choose `play_i2s_instance` or `cap_i2s_instance`.
- Risks/study notes: the resource passed to this platform device is the TDM MMIO slice, but access helpers subtract `ACP3x_PHY_BASE_ADDRESS`, so callers pass absolute offsets in “fake virtual” form. TDM and non-TDM share registers with mode bits toggled dynamically.
