# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_uc_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_uc_pmu.c`
- Purpose: HiSilicon UC (unified cache) uncore PMU driver with extra filter logic and a documented v2 counter-write erratum workaround.
- Important symbols: `HISI_UC_*` register definitions, `hisi_uc_pmu_check_filter()`, tracetag/srcid/uring filter helpers, and `hisi_uc_pmu_write_counter()` with the `HISI_PMU_V2` erratum path.
- Configuration surface: `format/` exposes `rd_req_en`, `uring_channel`, `srcid`, and `srcid_en`; `events/` enumerates UC-specific request/timing counters.
- Dependencies: reuses the generic HiSilicon framework for perf/IRQ/hotplug; ACPI only supplies device presence, not per-variant `dev_info`.
- Integration role: topology requires `sccl_id`, `ccl_id`, and `sub_id`; PMU name is `hisi_sccl%d_uc%d_%d`, and cleanup uses `devm_add_action_or_reset()` instead of a manual `.remove`.
- Risk: filter registers are global, so per-event filter programming is not isolated across concurrent events.
- Risk: the header extractor bug likely makes all `config1`-based filter parsing wrong here too, including the `srcid_en` dependency check.
- Risk: the v2 erratum workaround temporarily toggles the PMU global enable bit around counter writes; it is intentional but makes write semantics depend on wider PMU state.
- Study notes: `check_filter` is optional in the framework; UC is the clearest example of a concrete driver using it to reject impossible filter combinations.
