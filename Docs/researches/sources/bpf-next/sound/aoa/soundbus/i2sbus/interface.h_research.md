# Research: sources/bpf-next/sound/aoa/soundbus/i2sbus/interface.h

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/interface.h`
- Purpose: register map and bitfield definitions for the Apple I2S interface block.
- Important symbols/config: `struct i2s_interface_regs` models the 0x100-byte register space with explicit padding; macros define interrupt bits, serial-format fields, clock source constants, data-word-size fields, and clock-speed constants; inline helpers `i2s_sf_mclkdiv()` and `i2s_sf_sclkdiv()` encode divisor values into register fields.
- Dependencies/integration: consumed by `pcm.c` and `core.c` for MMIO programming and interrupt acknowledgement; the helpers are central to converting ALSA sample-rate choices into hardware serial-format values.
- Risks/study notes: several registers are documented as “unknown,” so the visible code only uses a subset; there is an obvious macro typo risk in `I2S_SF_EXT_SAMPLE_FREQ_INT_MASK`, which references `I2S_SF_SAMPLE_FREQ_INT_SHIFT` instead of the visible `I2S_SF_EXT_SAMPLE_FREQ_INT_SHIFT`.
