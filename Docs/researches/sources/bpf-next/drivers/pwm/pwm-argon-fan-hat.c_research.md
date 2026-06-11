# Research: sources/bpf-next/drivers/pwm/pwm-argon-fan-hat.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-argon-fan-hat.c`
- Purpose: waveform-based PWM adapter for the Argon40 Fan HAT over I2C, with a fixed ~30 kHz period.
- Important symbols: `ARGON40_FAN_HAT_PERIOD_NS`, register `0x80`, and waveform ops `round_waveform_tohw`, `round_waveform_fromhw`, `write_waveform`; hardware format is just a `u8` duty percentage.
- Dependencies/integration: I2C SMBus writes only, OF match `argon40,fan-hat`; relies on PWM core waveform support instead of `.apply`.
- Risks: no readback path because reads stop the fan; no polarity/offset support; duty is quantized to 0..100 percent and the core’s cached state may be the only readable state.
- Study notes: this is a clean example of the newer waveform API for hardware with simple percentage semantics.
