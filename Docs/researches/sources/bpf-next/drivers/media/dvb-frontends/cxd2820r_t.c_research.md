# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_t.c

Source group: `group-002108-c9e582544a63`
Grouped report: `Docs/researches/groups/group-002108-c9e582544a63_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_t.c`
- Purpose: DVB-T mode implementation for CXD2820R.
- Important symbols: bandwidth-specific parameter tables, `cxd2820r_set_frontend_t()` for mode programming and IF setup, `cxd2820r_read_status_t()` for lock/stat decoding, and `cxd2820r_get_frontend_t()` for reverse-mapping modulation/FEC/guard/transmission parameters.
- Dependencies: regmap bank 0, tuner `set_params/get_if_frequency`, and `intlog10()` for CNR.
- Integration role: selected by core for `SYS_DVBT`; provides tune settings suitable for zig-zag tuning (`step_size` and `max_drift` based on frontend step size).
- Risks: only 6/7/8 MHz bandwidths are accepted; raw parameter decodes have no default “unknown” assignments for some switch cases; BER counting is cumulative and restart-triggered through `priv->ber_running`.
- Study notes: status combines two independent observations (`sync` state and TS lock) into DVB frontend flags, similar to the DVB-C implementation.
