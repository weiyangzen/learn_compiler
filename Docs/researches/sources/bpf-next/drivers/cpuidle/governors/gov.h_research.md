# Research: sources/bpf-next/drivers/cpuidle/governors/gov.h

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/gov.h`
- Purpose: Shared governor constants for timer/range heuristics.
- Important symbols/config: `RESIDENCY_THRESHOLD_NS` and `SAFE_TIMER_RANGE_NS`.
- Dependencies: used by menu and TEO governors.
- Integration role: centralizes thresholds so governor heuristics speak the same units.
- Risks/study notes: values encode policy assumptions; changing them would affect idle-state/tick-stop behavior across multiple governors.
