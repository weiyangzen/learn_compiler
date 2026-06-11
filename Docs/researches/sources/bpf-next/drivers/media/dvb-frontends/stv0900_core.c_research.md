# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0900_core.c

Source group: `group-002123-ad9d8bf2db4f`
Grouped report: `Docs/researches/groups/group-002123-ad9d8bf2db4f_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0900_core.c`
- Purpose: main STV0900 implementation: register IO helpers, chip/shared-state lifetime management, initialization, tuning/search orchestration, signal metrics, transport-stream setup, DiSEqC control, and `dvb_frontend_ops` wiring.
- Important symbols/functions: shared-chip tracking uses `struct stv0900_inode` plus global `stv0900_first_inode`; register access is centralized in `stv0900_write_reg`, `stv0900_read_reg`, `stv0900_write_bits`, `stv0900_get_bits`; attach path is `stv0900_attach()` -> `stv0900_init_internal()` -> `stv0900_initialize()`.
- Initialization/configuration: `stv0900_initialize()` performs the startup sequence, loads `STV0900_InitVal`, conditionally applies `STV0900_Cut20_AddOnVal`, and sets FSPY / packet delineator defaults. `stv0900_init_internal()` then applies rolloff, TS mode, tuner type/address/IQ swap, and master clock configuration.
- Search/integration role: the frontend exposes custom search (`DVBFE_ALGO_CUSTOM`). `stv0900_search()` populates internal search parameters from `dtv_property_cache`, optionally programs MIS filtering via `stream_id`, then delegates the actual acquisition decision to `stv0900_algo(fe)` and reads `intp->result[demod]`. Status/BER/SNR/strength/uncorrected blocks are mapped back through standard DVB callbacks.
- Dependencies: relies on `stv0900_reg.h` for register/field labels, `stv0900_priv.h` for enums/state/prototypes, and `stv0900_init.h` for lookup tables and init scripts. It also uses Linux I2C, module, memory-allocation, and sleep APIs.
- Risks: the global inode list is unsynchronized, so shared-chip attach/release is not obviously safe against concurrency. Many I2C failures are only logged and not propagated immediately. Some helpers spin in polling loops (`while (FIFO_FULL)`) without timeout on the inner wait. Several functions accept `demod` but do not use it directly, implying dependence on register macro aliasing or external state setup.
- Study notes: read this file in layers: 1. register helpers, 2. shared-lifetime handling, 3. init/clock/TS/tuner setup, 4. search/metrics, 5. DiSEqC + frontend ops. The visible file assumes substantial behavior from other units (`stv0900_algo`, `stv0900_get_standard`, register alias macros).
