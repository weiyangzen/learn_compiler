# Research: sources/bpf-next/drivers/dpll/zl3073x/synth.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/synth.c`
Purpose: read-only synthesizer state fetch from control and synth mailbox registers. Important symbols: `zl3073x_synth_state_fetch()`, `zl3073x_synth_state_get()`, and the zero-denominator guard before using cached synth frequency. Integration/risk: synth state feeds output frequency calculations and DPLL-to-output routing; there is no setter here, so synths are treated as invariant topology/configuration from the driver’s perspective.
