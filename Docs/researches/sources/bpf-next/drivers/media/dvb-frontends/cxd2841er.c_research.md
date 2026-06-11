# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.c

Source group: `group-002108-c9e582544a63`
Grouped report: `Docs/researches/groups/group-002108-c9e582544a63_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.c`
- Purpose: large multi-standard Sony demodulator driver covering DVB-S/S2, DVB-T/T2, DVB-C, and ISDB-T variants, with explicit power-state machines and many mode-specific register sequences.
- Important symbols: `cxd2841er_priv` stores frontend, two I2C slave addresses, config, state machine, selected system, xtal, flags, and stat timing; state transitions are encoded by helpers like `shutdown_to_sleep_*`, `sleep_*_to_active_*`, `active_*_to_sleep_*`; `cxd2841er_attach_*()` selects ops based on chip ID and requested family.
- Configuration/deps: depends on `cxd2841er_config`/private header, Linux I2C, DVB stats, `intlog10/intlog2`, math64, and many feature flags such as `CXD2841ER_ASCOT`, `CXD2841ER_TS_SERIAL`, `CXD2841ER_EARLY_TUNE`, `CXD2841ER_AUTO_IFHZ`, `CXD2841ER_USE_GATECTRL`.
- Integration role: exposes two frontend personalities, one for S/S2 and one for terrestrial/cable; coordinates tuner programming, retune-with-carrier-offset correction, DiSEqC/tone for satellite, and per-standard stat extraction.
- Risks: this file is register-script heavy and largely opaque; many helpers ignore intermediate I2C return codes and continue; some formulas are explicitly empirical or approximate; `cxd2841er_t_c_ops` is a mutable global struct whose `info.name`/`delsys` are rewritten during attach, which is fragile if multiple chip variants coexist.
- Study notes: architecture is state-machine driven. For any standard, first identify allowed source/target states, then the band-specific programming helper, then the common `tune_done()` and stats readers. The DVBv5 stats path is centralized in `cxd2841er_get_frontend()`, rate-limited to once per second after lock.
