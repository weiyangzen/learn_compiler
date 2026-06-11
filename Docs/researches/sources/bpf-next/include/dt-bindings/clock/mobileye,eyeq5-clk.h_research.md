# Research: sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq5-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mobileye,eyeq5-clk.h`
Purpose: Mobileye EyeQ family binding header combining several SoC variants in one file: EyeQ5 central/peripheral PLLs and descendants, EyeQ6L central PLLs, EyeQ6H central/west/south/accelerator domains. Important symbols are grouped by variant prefixes (`EQ5C_*`, `EQ6LC_*`, `EQ6HC_*`).
Dependencies/integration: consumers must use variant-specific compatible/provider pairings; numeric spaces restart per variant and per domain. Risks/study notes: this is not one unified clock namespace, and child clocks are explicitly documented by comments rather than separate providers.
