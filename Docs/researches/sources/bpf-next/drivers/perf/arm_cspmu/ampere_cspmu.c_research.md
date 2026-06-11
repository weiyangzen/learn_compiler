# Research: sources/bpf-next/drivers/perf/arm_cspmu/ampere_cspmu.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/ampere_cspmu.c`
- Purpose: Ampere-specific backend for CoreSight architecture PMUs, currently focused on AmpereOne MCU PMU event catalogs and filter programming.
- Important symbols/configuration: `struct ampere_cspmu_ctx`; `SOC_PMU_EVENT_ATTR_EXTRACTOR` helpers decode event/threshold/rank/bank fields; large `ampereone_mcu_pmu_event_attrs` and matching format attrs define sysfs ABI; backend overrides `set_cc_filter`, `set_ev_filter`, `validate_event`, `get_name/event_attrs/format_attrs`.
- Dependencies/integration: plugs into generic `arm_cspmu` through `arm_cspmu_impl_register()` and `struct arm_cspmu_impl_ops`; writes vendor aux registers `PMAUXR0..2` for global filter state.
- Risks/constraints: group validation requires all events in use to share identical threshold/rank/bank, because filtering is global not per-counter; `PMAUXR3` is defined but unused; `set_cc_filter()` is intentionally empty because `PMCCFILTR` is RES0.
- Study notes: this backend is small because it reuses generic counter management completely; the substantive logic is vendor ABI definition and “all events must share one filter tuple” enforcement.
