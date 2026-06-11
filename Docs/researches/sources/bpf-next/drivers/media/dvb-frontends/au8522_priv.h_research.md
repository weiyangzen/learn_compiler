# Research: sources/bpf-next/drivers/media/dvb-frontends/au8522_priv.h

Source group: `group-002107-d38330f147a0`
Grouped report: `Docs/researches/groups/group-002107-d38330f147a0_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_priv.h`
- Purpose: shared private header for AU8522 analog/digital support.
- Important symbols/config:
  - `struct au8522_state` is the core shared object: I2C client/adapter, mode, frontend, analog V4L2 subdev state, LED and cached tuning state.
  - Mode constants `AU8522_ANALOG_MODE`, `AU8522_DIGITAL_MODE`, `AU8522_SUSPEND_MODE`.
  - Large register/magic-value namespace for analog TV decoder, digital demod, GPIO, audio, and preset operating values.
- Dependencies: pulls in both DVB and V4L2/media-controller headers plus `tuner-i2c.h`, showing this chip is a hybrid analog/digital device with shared state.
- Integration role: defines the ABI between `au8522_dig.c` and the common/analog implementation files via shared helpers and register constants.
- Risks:
  - Header is dense with raw register definitions and preset constants; maintainability depends on matching datasheet semantics not present here.
  - Many “still need to be refactored” style value defines suggest accumulated board-tuning knowledge rather than clean abstractions.
- Study notes: start with `struct au8522_state`, then the exported helper prototypes, then only the register blocks actually referenced by `au8522_dig.c` to avoid drowning in analog-only definitions.
