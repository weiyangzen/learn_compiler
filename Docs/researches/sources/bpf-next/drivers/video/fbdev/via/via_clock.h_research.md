# Research: sources/bpf-next/drivers/video/fbdev/via/via_clock.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_clock.h`
Purpose: public types and small helpers for the clock subsystem. Important symbols: `enum via_clksrc`, `struct via_pll_config`, `struct via_clock`, and inline frequency helpers `get_pll_internal_frequency()` / `get_pll_output_frequency()`. Dependencies/integration: consumed by code that computes/programs display and engine clocks. Risks/study notes: no validation of divisor/rshift ranges; callers must obey chip constraints supplied elsewhere.
