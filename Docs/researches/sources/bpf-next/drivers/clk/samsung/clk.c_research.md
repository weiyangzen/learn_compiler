# Research: sources/bpf-next/drivers/clk/samsung/clk.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk.c`
Provides the reusable Samsung clock-provider infrastructure: provider allocation, registration helpers for aliases/fixed/mux/div/gate clocks, save/restore support, auto clock-gating support, and CMU-wide registration. Key symbols are `samsung_clk_init()`, `samsung_clk_register_*()`, `samsung_clk_extended_sleep_init()`, `samsung_register_auto_gate()`, `samsung_cmu_register_clocks()`, and `samsung_cmu_register_one()`. Dependencies are CCF, regmap/syscon, DT, and syscore APIs; integration role is the shared backend used by SoC-specific clock drivers. Risks/study notes: `auto_clock_gate` behavior silently depends on resource size (`0x10000`), sleep caches are global list-managed state, and gate registration switches behavior based on provider flags rather than per-clock data.
