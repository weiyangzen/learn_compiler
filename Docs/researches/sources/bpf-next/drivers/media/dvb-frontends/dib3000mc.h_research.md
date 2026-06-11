# Research: sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.h

Source group: `group-002110-f149ababf3ba`
Grouped report: `Docs/researches/groups/group-002110-f149ababf3ba_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.h`
- Purpose: public configuration and exported-helper header for the DiB3000MC/P demod.
- Important symbols: `struct dib3000mc_config` defines AGC configuration, impulse/phase-noise modes, PWM behavior, mobility mode, and MPEG-TS framing choice; exports include attach, I2C enumeration, tuner I2C master access, PID control, PID parse, and runtime config update.
- Dependencies: `dibx000_common.h` for AGC config and I2C master types; Kconfig stubs gate the main attach/enumeration accessors.
- Integration role: board and bridge code use this to instantiate demods, enumerate multiple chips on one bus, and access the gated tuner I2C master behind the demod.
- Risks: only the main constructor/enumeration/tuner-I2C helpers are stubbed under disabled Kconfig; `dib3000mc_pid_control()`, `dib3000mc_pid_parse()`, and `dib3000mc_set_config()` remain declared unconditionally, so build-time dependency management matters.
- Study notes: compared with `dib3000.h`, this header exposes a richer demod-side control surface because the MC/P variant participates in more of the transport and tuner-topology management.
