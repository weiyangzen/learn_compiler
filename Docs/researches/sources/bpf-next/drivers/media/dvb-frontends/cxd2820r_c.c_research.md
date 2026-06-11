# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_c.c

Source group: `group-002108-c9e582544a63`
Grouped report: `Docs/researches/groups/group-002108-c9e582544a63_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_c.c`
- Purpose: DVB-C Annex A mode implementation for the CXD2820R family.
- Important symbols: `cxd2820r_set_frontend_c()` programs mode-specific register tables, tuner IF frequency, and starts acquisition; `cxd2820r_read_status_c()` computes lock/strength/CNR/BER into DVBv5 stats.
- Dependencies: uses `cxd2820r_priv`, dual-regmap access, tuner callbacks `set_params` and `get_if_frequency`, and `intlog2()` for CNR calculation.
- Integration role: called by the core dispatcher when `delivery_system == SYS_DVBC_ANNEX_A`.
- Risks: tuning fails hard if the tuner lacks `get_if_frequency`; BER accumulation is stateful via `priv->ber_running` and `priv->post_bit_error`, so reset semantics matter; raw-to-dB conversions are formula-driven and chip-specific.
- Study notes: the register table only replays when switching into DVB-C from another delivery system, reducing churn on retunes.
