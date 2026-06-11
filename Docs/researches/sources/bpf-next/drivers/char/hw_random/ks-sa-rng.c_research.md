# Research: sources/bpf-next/drivers/char/hw_random/ks-sa-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/ks-sa-rng.c`
- Purpose: TI Keystone Security Accelerator TRNG driver using syscon control, explicit startup/refill timing, and the older hwrng `data_present/data_read` API.
- Important symbols: startup/refill cycle constants, `ks_sa_rng_init()` programming SA syscon and TRNG registers, `ready_ts`/`refill_delay_ns` timing model, `ks_sa_rng_data_present()` delaying until expected ready time.
- Dependencies: platform MMIO, syscon/regmap phandle `ti,syscon-sa-cfg`, clock, runtime PM, DT compatible `"ti,keystone-rng"`.
- Integration role: Bridges the SA subsystem’s RNG block into the generic hwrng core while respecting hardware refill cadence.
- Risks: Timing model assumes clock-derived delays are accurate; `data_present` sleeps based on predicted readiness rather than pure status polling; remove only handles PM, with hwrng unregistration delegated to devm.
- Study notes: Random output is 64 bits split across `output_l/output_h`.
