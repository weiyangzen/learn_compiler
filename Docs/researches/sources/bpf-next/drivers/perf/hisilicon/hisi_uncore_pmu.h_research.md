# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.h

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.h`
- Purpose: common HiSilicon uncore PMU ABI for drivers under `drivers/perf/hisilicon/`; defines shared structs, helper macros, and exported function prototypes.
- Important symbols: `struct hisi_uncore_ops`, `struct hisi_pmu_dev_info`, `struct hisi_pmu_hwevents`, `struct hisi_pmu_topology`, `struct hisi_pmu`, `HISI_EVENTID_MASK`, and `HISI_GET_EVENTID`.
- Configuration helpers: `HISI_PMU_FORMAT_ATTR` and `HISI_PMU_EVENT_ATTR` build sysfs attributes; `HISI_PMU_EVTYPE_SHIFT(idx)` encodes four 8-bit event selectors per 32-bit register.
- Dependency role: every HiSilicon concrete PMU driver includes this header and must populate `ops`, `pmu_events.attr_groups`, counter sizing, topology, and `dev_info`.
- Risk: `HISI_PMU_EVENT_ATTR_EXTRACTOR(name, config, hi, lo)` ignores its `config` argument and always extracts from `event->attr.config`; all drivers using it for `config1` filters appear wrong as written.
- Risk: `HISI_MAX_COUNTERS` is fixed at `0x18`; drivers with more counters would silently outgrow `hw_events[]` and `used_mask`.
- Study notes: the topology union explains the SCCL/SICL/SCL naming differences seen across drivers; read this before interpreting `sccl_id`, `sicl_id`, and `index_id` checks elsewhere.
