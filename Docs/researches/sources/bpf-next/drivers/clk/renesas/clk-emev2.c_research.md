# Research: sources/bpf-next/drivers/clk/renesas/clk-emev2.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/clk-emev2.c`
Purpose: early-init EMMA Mobile EV2 clock support that also pokes SMU reset/clock-selection registers directly.

- Important symbols: global `smu_base`; `emev2_smu_init()` deasserts resets and programs STI clock source; `emev2_smu_clkdiv_init()` and `emev2_smu_gclk_init()` register divider and gate clocks from DT nodes.
- Dependencies: MMIO access, OF matching/mapping, CCF divider/gate registration.
- Integration role: provides simple DT-declared clocks and performs one-time SMU setup before those clocks are consumed.
- Risks: pervasive `BUG_ON` for missing nodes/mappings; uses a global MMIO pointer and no teardown; direct reset deassertion in clock init couples policy and clock registration tightly.
- Study notes: much more ad hoc than later Renesas drivers; this is essentially boot firmware handoff cleanup plus small clock providers.
