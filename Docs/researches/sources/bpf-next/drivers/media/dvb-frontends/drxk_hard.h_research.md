# Research: sources/bpf-next/drivers/media/dvb-frontends/drxk_hard.h

Source group: `group-002115-bfa4686a1ded`
Grouped report: `Docs/researches/groups/group-002115-bfa4686a1ded_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxk_hard.h`
- Purpose: private driver header defining DRX-K software-visible enums, configuration structs, runtime state, power modes, lock constants, and versioning/timing constants.
- Important symbols/configuration: `enum operation_mode`, `enum drx_power_mode`, `enum e_drxk_state`, and `enum e_drxk_constellation` define the driver’s main state machine vocabulary. `struct s_cfg_agc` and `struct s_cfg_pre_saw` carry RF/IF AGC and pre-SAW tuning knobs used throughout standard setup. `struct drxk_state` is the central per-device container: frontend handle, cached frontend properties, bus/device state, AGC configs, MPEG output settings, firmware pointer, GPIO/I2C bridge controls, and chip capability flags.
- Dependencies: directly includes `drxk_map.h` for the register ABI; relies on DVB and kernel types that come from included frontend headers in implementation files.
- Integration role: this header is the contract between the DRX-K implementation file and any companion code that allocates/configures a DRX-K frontend. It concentrates all mutable runtime state in one structure, which explains why most implementation helpers take `struct drxk_state *`.
- Risks: `struct drxk_state` is very large and mixes persistent board config, current runtime state, cached measurements, and firmware bookkeeping, which raises maintenance risk and makes partial initialization bugs easier. Some field naming is legacy/inconsistent (`m_ts_clockk_strength`, `m_b_*`, mixed camel/snake style), which makes audit work slower.
- Study notes: map fields back to the setup routines in `drxk_hard.c`; e.g. AGC/pre-SAW members are populated in `init_state()` and then consumed by `set_*_standard()` and `set_agc_*()`.
