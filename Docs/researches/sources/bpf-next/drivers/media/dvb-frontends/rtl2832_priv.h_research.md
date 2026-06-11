# Research: sources/bpf-next/drivers/media/dvb-frontends/rtl2832_priv.h

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_priv.h`
- Purpose: private RTL2832 internals: device state, register-field enum/table types, and tuner-specific initialization tables.
- Important symbols/config:
  - `struct rtl2832_dev` holds runtime state: regmap, mux, frontend, BER counters, delayed I2C-gate work, PID bitmap.
  - `enum DVBT_REG_BIT_NAME` is the symbolic namespace consumed by `rtl2832.c`’s `registers[]`.
  - `rtl2832_tuner_init_*[]` tables provide tuner-specific AGC, IF, inversion, GPIO, and ADC settings.
- Dependencies/integration:
  - Included only by RTL2832 implementation files.
  - Depends on Linux `regmap`, `math64`, `bitops`, `int_log`, and public `rtl2832.h`.
- Risks:
  - Enum/table alignment is critical: `registers[]` in `rtl2832.c` assumes exact index correspondence.
  - Tuner tables encode hardware behavior as constants with almost no validation.
- Study notes:
  - This file is the real hardware description layer for RTL2832.
  - Compare tuner tables to see which knobs differ by frontend pairing.
