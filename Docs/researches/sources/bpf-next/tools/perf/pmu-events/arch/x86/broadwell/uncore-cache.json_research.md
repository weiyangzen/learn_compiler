# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-cache.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-cache.json`
- Purpose: Broadwell uncore cache/CBox event catalog for LLC lookup states, snoop responses, and package-level uncore clocking.
- Important symbols/configuration: `UNC_CBO_CACHE_LOOKUP.*` distinguishes request type (`ANY`, `READ`, `WRITE`) and MESI result (`M`, `ES`, `I`, `MESI`); `UNC_CBO_XSNP_RESPONSE.*` covers cross-core snoop outcomes; `UNC_CLOCK.SOCKET` is a fixed uncore clock counter. Records add `Unit` and `PerPkg=1`, with counters limited to `0,1` or `FIXED`.
- Dependencies: uncore PMU units must exist and be addressed by unit name, mainly `CBOX` and `cbox_0`. These are package-scoped rather than per-core events.
- Integration role: supports LLC and snoop/coherency analysis that core PMU events cannot express directly, especially package-level cache hit-state and snoop-response measurements.
- Risks: uncore events are not interchangeable with core events; users must select the right PMU unit and aggregation scope. MESI-state distinctions are precise but easy to misuse if the consumer assumes all LLC hits are equivalent.
- Study notes: this file is compact and structured. The main pattern is “lookup type + coherence state,” which makes it easier to map to cache-coherency questions than the much denser core offcore-response table.
