# Research: sources/bpf-next/arch/arm/include/asm/topology.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/topology.h`
Purpose: wires ARM CPU-topology/frequency-invariance helpers into generic scheduler hooks. Key symbols/config: scheduler macro overrides for freq scale/capacity/HW pressure/topology update, or empty init/store stubs when topology support is off. Dependencies/integration: ties ARM topology code into generic `arch_topology`. Risks/study notes: BL switcher disables frequency invariance override.
