# Research: sources/bpf-next/drivers/sh/clk/core.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/clk/core.c`
- Purpose: legacy SH clock framework implementing registration, parent/child topology, enable/disable refcounting, rate propagation, mapping of clock registers, and simple suspend/resume restoration.
- Key symbols/config: global `clock_list`, `root_clks`, `allow_disable`; APIs like `clk_register()`, `clk_enable()`, `clk_disable()`, `clk_set_rate()`, `clk_set_parent()`, `recalculate_root_clocks()`, and rate-rounding helpers.
- Dependencies/integration: uses `struct clk`/`struct sh_clk_ops` from `linux/sh_clk.h`, cpufreq frequency tables, syscore resume hooks, and I/O mappings via `struct clk_mapping`.
- Risks: custom legacy API, not CCF; mutable global clock lists under mixed spinlock/mutex protection; mapping lifetime is manual; boot-time `allow_disable` suppresses hardware disables until late init.
- Study notes: the framework is tree-based: mapping setup on register, recursive rate propagation on parent/rate changes, and refcounted parent enable/disable chaining.
