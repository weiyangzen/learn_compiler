# Research: sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.h

Source group: `group-002112-f64602fcc782`
Grouped report: `Docs/researches/groups/group-002112-f64602fcc782_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.h`
- Purpose: shared ABI/header for DiB demodulator-family drivers. It centralizes I2C-master state, band/AGC/PLL config structs, tune-state enums, GPIO/subband descriptors, and demod output mode constants.
- Important symbols:
  - `enum dibx000_i2c_interface` and `struct dibx000_i2c_master` define the synthetic bus abstraction.
  - Hardware config structs: `dibx000_agc_config`, `dibx000_bandwidth_config`.
  - Frontend orchestration enums/constants: `frontend_tune_state`, `FE_STATUS_*`, `FE_CALLBACK_TIME_NEVER`.
  - Bus access flags: `DATA_BUS_ACCESS_MODE_*`.
  - Board control structs: `dibGPIOFunction`, `dibSubbandSelection`.
  - Output/input mode constants such as `OUTMODE_MPEG2_FIFO`, `INPUT_MODE_DIVERSITY`.
- Dependencies: Linux I2C and mutex types are assumed by `struct dibx000_i2c_master`.
- Integration role: this is the type contract joining board configs, family-shared helpers, and chip-specific drivers like DiB8000/9000.
- Risks:
  - `BAND_OF_FREQUENCY()` ordering is nonintuitive and should be read carefully; it depends on ascending comparisons, not named ranges.
  - Several magic-number enums and status codes are driver-private conventions rather than standard DVB API values.
- Study notes: this header is the best map of the DiB family control model; most chip drivers translate between these generic structs/enums and chip-specific firmware/register formats.
