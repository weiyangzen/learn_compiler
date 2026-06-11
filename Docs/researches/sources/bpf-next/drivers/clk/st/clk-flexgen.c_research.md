# Research: sources/bpf-next/drivers/clk/st/clk-flexgen.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/st/clk-flexgen.c`
- Purpose: implements ST “flexgen” clocks as composite crossbar + predivider gate/divider + final gate/divider, with optional async/sync control mode.
- Important symbols/configuration: `struct flexgen`, `flexgen_ops`, `clk_register_flexgen()`, and `st_of_flexgen_setup()` are the core path; `clk_best_div()` and `flexgen_set_rate()` encode divider strategy, preferring `fdiv` for divisors `<= 64`.
- Dependencies/integration: uses generic `clk_mux_ops`, `clk_gate_ops`, `clk_divider_ops`; compatible-specific `clkgen_data` tables provide flags, mode, and optional hardcoded output names/critical flags.
- Risks/study notes: registration allocates per-output state and leaves provider lifetime to DT init; error cleanup is partial but acceptable for early boot registration; control-mode handling directly twiddles the sync gate register before divisor programming, so hardware semantics of that bit are critical.
