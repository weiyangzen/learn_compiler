# Research: sources/bpf-next/include/dt-bindings/regulator/maxim,max77802.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/maxim,max77802.h`
Purpose: MAX77802 regulator operating modes. Important symbols: `MAX77802_OPMODE_LP` and `MAX77802_OPMODE_NORMAL`. Dependencies: none. Integration: DTS regulator nodes use these values for mode properties. Risks/study: unusual numeric values `1` and `3` imply direct register encodings rather than dense logical enums.
