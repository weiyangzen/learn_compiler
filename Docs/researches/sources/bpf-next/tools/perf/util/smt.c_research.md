# Research: sources/bpf-next/tools/perf/util/smt.c

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/smt.c`
- Purpose: determines whether SMT is enabled and whether a system-wide CPU selection is effectively “core-wide”.
- Important symbols/config: `smt_on()` caches one-time detection; `core_wide()` requires system-wide capture and either SMT-off or full sibling coverage via topology checks.
- Dependencies: sysfs helper `sysfs__read_int`, CPU topology helpers `cpu_topology__smt_on`, `cpu_topology__core_wide`, and `online_topology()`.
- Integration role: informs perf decisions that depend on whether recording covers all SMT siblings of a core.
- Risks: `smt_on()` caches forever, so runtime SMT toggles after first call are ignored; fallback behavior depends on topology data quality when sysfs is unavailable.
- Study notes: the logic is intentionally cheap after first use; `core_wide()` is conservative and bails out immediately for non-system-wide sessions.
