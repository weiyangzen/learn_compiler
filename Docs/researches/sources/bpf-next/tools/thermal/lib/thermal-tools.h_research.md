# Research: sources/bpf-next/tools/thermal/lib/thermal-tools.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/thermal-tools.h`
- Purpose: umbrella header re-exporting common thermal utility modules.
- Important symbols: includes `log.h`, `mainloop.h`, `uptimeofday.h`.
- Integration role: convenience include for tools like `thermal-engine`.
- Risks: guard macro is `__THERMAL_TOOLS`, a short generic name with some collision risk.
- Study notes: this file contains no logic, just API aggregation.
