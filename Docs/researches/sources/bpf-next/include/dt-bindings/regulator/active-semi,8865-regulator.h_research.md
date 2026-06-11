# Research: sources/bpf-next/include/dt-bindings/regulator/active-semi,8865-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/active-semi,8865-regulator.h`
Purpose: ACT8865 regulator mode constants. Important symbols: `ACT8865_REGULATOR_MODE_FIXED`, `NORMAL`, `LOWPOWER`. Dependencies: none. Integration: DTS regulator nodes use these in `regulator-initial-mode` or allowed-mode properties. Risks/study: comments document that “normal” applies to LDOs while “fixed” is DCDC-specific, so drivers must validate per regulator type.
