# Research: sources/bpf-next/drivers/dpll/zl3073x/synth.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/synth.h`
Purpose: synthesizer state definition and inline helpers to derive attached DPLL, frequency, and enabled state. Important symbols: `struct zl3073x_synth`, `zl3073x_synth_dpll_get()`, `zl3073x_synth_freq_get()`, `zl3073x_synth_is_enabled()`. Integration/risk: tiny but foundational utility header for output registration and frequency computations; any math/bitfield mistake propagates broadly.
