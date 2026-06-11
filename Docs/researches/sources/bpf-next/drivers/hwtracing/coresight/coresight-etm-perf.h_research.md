# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.h

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm-perf.h`
- Purpose: shared perf-facing definitions for ETM drivers.
- Important symbols: `ETM_ADDR_CMP_MAX`, `ATTR_CFG_FLD_*` bitfield layout macros, `struct etm_filter`, `struct etm_filters`, `struct etm_event_data`, and `etm_perf_sink_config()`.
- Configuration ABI: the `ATTR_CFG_FLD_*` macros define how perf `attr.config`, `config2`, and `config3` encode ETM options. This is the contract behind the PMU `format/` attributes.
- Dependencies: `coresight-priv.h`, perf AUX handle access, and the ETM address-type enum from CoreSight internals.
- Integration role: ETM3.x and ETM4.x drivers consume `event->hw.addr_filters` as `struct etm_filters`; perf core alloc/setup code in `coresight-etm-perf.c` allocates and fills these objects.
- Risks: field positions are effectively userspace ABI; changing them would break perf tooling. `etm_event_data` owns per-CPU path pointers and sink config lifetime, so misuse can leak or double-free sink state.
- Study notes: `contextid1` and `contextid2` are intentionally separate fields; `contextid` compatibility behavior is implemented in the `.c` file, not here.
