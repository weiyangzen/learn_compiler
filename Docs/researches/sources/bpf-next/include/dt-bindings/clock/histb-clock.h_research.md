# Research: sources/bpf-next/include/dt-bindings/clock/histb-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/histb-clock.h`
HiSTB binding defines one namespace for core CRG clocks and another for MCU CRG clocks. Peripheral coverage is broad but straightforward; the main integration risk is that MCU CRG IDs restart at 1, so the provider phandle, not the raw integer, disambiguates the ABI.
