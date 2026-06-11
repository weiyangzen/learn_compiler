# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0900_priv.h

Source group: `group-002123-ad9d8bf2db4f`
Grouped report: `Docs/researches/groups/group-002123-ad9d8bf2db4f_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0900_priv.h`
- Purpose: private contract for the STV0900 driver: macros, enums, internal state structs, and cross-file function declarations.
- Important symbols/configuration: helper macros `INRANGE`, `MAKEWORD`, `LSB`, `MSB`, and `dprintk`; enums defining search states, standards, FEC/modulation/modcod, clocking, DiSEqC, and single-vs-dual demod modes; `struct stv0900_internal` as the shared per-chip state and `struct stv0900_state` as the per-frontend wrapper.
- Data model: `struct stv0900_internal` stores per-demod search inputs/results (`freq`, `symbol_rate`, `srch_*`, `result`, `err`) plus shared hardware properties (`i2c_adap`, `i2c_addr`, `clkmode`, `chip_id`, `quartz`, `mclk`, `dmds_used`).
- Dependencies/integration role: this header underpins both the core driver and the init-data header. It intentionally exposes internal-only APIs such as `stv0900_start_search`, `stv0900_get_optim_carr_loop`, and `stv0900_algo`.
- Risks: include-order fragility is visible here because the file uses `struct stv0900_reg` and `struct stv0900_config` without including the public header that defines them. `struct stv0900_table` embeds a fixed `table[500]`, which is larger than any visible lookup table and increases static object size.
- Study notes: this is the best place to learn the driver’s vocabulary before reading the core logic. The enums map directly onto hardware modes and register-programming branches seen in `stv0900_core.c`.
