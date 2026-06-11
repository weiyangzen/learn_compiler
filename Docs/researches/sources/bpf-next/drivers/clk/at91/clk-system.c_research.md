# Research: sources/bpf-next/drivers/clk/at91/clk-system.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-system.c`
Purpose: Implements system clocks toggled through SCER/SCDR/SCSR, with special readiness polling for programmable clock outputs (`id` 8..15). Important symbols are `struct clk_system`, `is_pck()`, `clk_system_prepare()`, and `at91_clk_register_system()`. Dependencies are `regmap`, common clock prepare/unprepare semantics, and parent clock names from SoC setup or DT compat code. Integration role is to expose clocks like `ddrck`, `uhpck`, `udpck`, and `pck0/pck1` once their parent clocks already exist. Risks/study notes: ready polling for PCKs has no timeout, and criticality is entirely caller-specified through `flags`.
