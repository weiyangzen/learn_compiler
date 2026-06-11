# Research: sources/bpf-next/tools/perf/arch/arm64/util/pmu.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/pmu.c`
- Purpose: arm64 helper to read core PMU “slots per cycle”.
- Important symbols: `tool_pmu__cpu_slots_per_cycle()`.
- Dependencies: PMU discovery, fs helpers, `filename__read_ull`.
- Integration role: exposes microarchitectural slot-count capability to higher perf tooling.
- Risks/study notes: silently returns 0 if PMU or sysfs data is unavailable.
