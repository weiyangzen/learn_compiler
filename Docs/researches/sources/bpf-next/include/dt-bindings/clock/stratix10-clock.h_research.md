# Research: sources/bpf-next/include/dt-bindings/clock/stratix10-clock.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stratix10-clock.h`
Purpose: Intel Stratix 10 clock IDs grouped as fixed-rate, fixed-factor, PLL, peripheral-derived, and gated clocks. Important symbols: `STRATIX10_NUM_CLKS` bounds the namespace; pairs of `MAIN_*` and `PERI_*` clocks reflect alternate parent PLL domains. Dependencies/integration: used by the Stratix10 clock manager/provider and DT consumers. Risks/study: several “free” clocks sit between derived and gated sections; consumers should rely on names, not assumptions about gating or parentage from numeric ranges alone.
