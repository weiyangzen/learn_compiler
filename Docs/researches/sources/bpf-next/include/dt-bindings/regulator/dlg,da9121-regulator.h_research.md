# Research: sources/bpf-next/include/dt-bindings/regulator/dlg,da9121-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/dlg,da9121-regulator.h`
Purpose: DA9121 regulator mode and ripple-cancel constants. Important symbols: force-PFM/PWM/auto modes and ripple-cancel levels `NONE/SMALL/MID/LARGE`. Dependencies: none. Integration: DTS can configure both operating mode and ripple-cancel behavior. Risks/study: two independent enum sets share the file; match property to enum carefully.
