# Research: sources/bpf-next/include/dt-bindings/power/summit,smb347-charger.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/summit,smb347-charger.h`
Purpose: SMB347/SMB3xx charger binding constants. Important symbols: thermal compensation mode, charge-enable control mode, and INOK/SYSOK polarity selectors. Dependencies: none. Integration: DTS charger nodes use these values for configuration properties. Risks/study: small but behaviorally important enums because they affect charge safety/control wiring interpretation.
