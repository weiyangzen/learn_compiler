# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/other.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/other.json`
- Purpose: miscellaneous Lunarlake PMU event catalog outside the main thematic files.
- Important symbols/config: mixed `cpu_core` and `cpu_atom` events; raw encodings via `EventCode`/`UMask`; offcore response filters via `MSRIndex`/`MSRValue` on `OCR.*`; examples include `ASSISTS.*`, `BUS_LOCK.*`, `DYNAMIC_PREFETCH_THROTTLER.*`, `OCR.*`, `XQ.*`, and `XQ_PROMOTION.*`.
- Dependencies/integration: these definitions plug into perf’s x86 PMU tables and rely on the matching PMU unit type plus, for `OCR.*`, extra MSR programming support.
- Risks: same event family may have different encodings or unit coverage across `cpu_atom` and `cpu_core`; OCR filters are easy to misuse because the event name alone is insufficient without the paired MSR mask.
- Study notes: the file is a catch-all; group events mentally by assist/locking, prefetch throttling, offcore response filtering, and queue-pressure/promotion behavior.
