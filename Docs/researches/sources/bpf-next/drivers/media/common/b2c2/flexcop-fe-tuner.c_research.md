# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-fe-tuner.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-fe-tuner.c`
- Purpose: frontend/tuner attachment matrix for many FlexCop board variants, plus low-level satellite SEC voltage/tone/DiSEqC helpers.
- Important symbols: `FE_SUPPORTED` compile-time gating, many per-board attach routines (`skystar2_rev27_attach`, `airstar_dvbt_attach`, `cablestar2_attach`, `skystarS2_rev33_attach`, etc.), `flexcop_frontend_init`, `flexcop_frontend_exit`, and satellite helpers like `flexcop_set_voltage`, `flexcop_set_tone`, `flexcop_send_diseqc_msg`.
- Dependencies/integration: heavy dependence on DVB frontend/tuner modules selected in Kconfig; uses FlexCop I2C adapters, register read/write callbacks, and board-type detection order encoded in `flexcop_frontends[]`.
- Risks: frontend probing is ordered and stateful; wrong early-positive attaches could mask later better matches. Some attach paths tweak shared I2C adapter flags (`no_base_addr`) and must restore them on failure. Several helpers are compiled out depending on reachable frontend configs, so behavior is build-dependent.
- Study notes: this file is effectively a hardware database plus glue. `flexcop_frontend_init()` iterates through attach candidates, temporarily setting `fc->dev_type` before probe because some workarounds depend on the guessed board type.
