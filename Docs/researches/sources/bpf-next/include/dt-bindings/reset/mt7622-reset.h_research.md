# Research: sources/bpf-next/include/dt-bindings/reset/mt7622-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt7622-reset.h`
Purpose: MT7622 reset IDs across INFRACFG, PERICFG, TOPRGU, PCIe/SATA, SSUSB, and ETHSYS. Important symbols: grouped subsystem reset enums for multiple providers. Dependencies: none. Integration: DTS uses these IDs with the specific reset controller block serving each subsystem. Risks/study: many namespaces in one header; same numeric ID can mean different things under different providers.
