# Research: sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.c

Source group: `group-002110-f149ababf3ba`
Grouped report: `Docs/researches/groups/group-002110-f149ababf3ba_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.c`
- Purpose: driver for the DiB3000MC/P COFDM demodulator, covering chip identification, bandwidth/timing setup, AGC/PWM programming, auto-search, tuning, output mode control, tuner I2C master exposure, and PID filtering.
- Important symbols: `struct dib3000mc_state` stores config, I2C master, bandwidth/timing cache, device ID, and SFN workaround state; `dib3000mc_init()`, `dib3000mc_set_bandwidth()`, `dib3000mc_set_channel_cfg()`, `dib3000mc_autosearch_*()`, `dib3000mc_tune()`, and `dib3000mc_i2c_enumeration()` are the core flows.
- Dependencies: DVB frontend API, I2C, `dib3000mc.h`, and `dibx000_*` helpers for AGC config and tuner I2C master creation.
- Integration role: this demod can sit in more complex DiBcom stacks. It exposes a tuner-side I2C adapter, supports multi-demod enumeration/readdressing, and exports PID parsing helpers for host code.
- Risks: hierarchy/coderate programming in `dib3000mc_set_channel_cfg()` contains visibly hard-coded logic (`switch (HIERARCHY_1)`, `if (1 == 1)`, forced HP code-rate path), so hierarchical-mode handling is effectively not parameter-driven in the visible code; `read_snr()` always returns zero; register access allocates/free small buffers on every transaction.
- Study notes: auto-search programs a synthetic “search channel” then polls IRQ register `511`; the optional module parameter `buggy_sfn_workaround` alters tune-time ISI/phase-shift settings; output mode setup is central because the demod can drive high-Z, parallel TS, serial TS, FIFO, or diversity modes.
