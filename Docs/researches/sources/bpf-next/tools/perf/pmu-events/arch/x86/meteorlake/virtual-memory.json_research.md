# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/virtual-memory.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/virtual-memory.json`
Purpose: Meteor Lake TLB and page-walk event catalog across load, store, and instruction-side translation activity, again split between `cpu_atom` and `cpu_core`.

Important symbols/configuration: principal families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, plus `LD_HEAD.DTLB_MISS_AT_RET`. Important dimensions are STLB hit vs walk, active vs pending vs completed walks, and page-size specialization (`_4K`, `_2M_4M`, `_1G`). `cpu_core` entries use event codes `0x11`/`0x12`/`0x13`; many `cpu_atom` counterparts use `0x08`, `0x49`, or `0x85`.

Dependencies/integration role: translation-side PMU data for diagnosing TLB locality, walk pressure, and retirement blockage. The file complements cache/memory events by exposing address-translation overhead.

Risks: same event family names map to different encodings between core and atom units. “Pending” events are cycle-accumulating occupancy measures, not walk counts; “active” uses `CounterMask` thresholds on some core events. Page-size-specific subevents are partial views of the aggregate walk metrics.

Study notes: first classify each event by access type (load/store/ifetch), then by outcome (STLB hit, walk completed, walk pending/active). That yields a clean mental model of translation behavior.
