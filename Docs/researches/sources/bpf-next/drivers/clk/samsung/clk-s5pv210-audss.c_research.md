# Research: sources/bpf-next/drivers/clk/samsung/clk-s5pv210-audss.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-s5pv210-audss.c`
Implements a standalone platform driver for the S5PV210 audio subsystem clock block. `s5pv210_audss_clk_probe()` maps three local registers (`ASS_CLK_SRC/DIV/GATE`), fetches upstream clocks by name, builds mux/divider/gate `clk_hw`s manually, publishes them through `of_clk_add_hw_provider()`, and under `CONFIG_PM_SLEEP` saves/restores the block with syscore hooks. It depends directly on generic CCF registration APIs instead of Samsung’s table-driven helpers; integration is via DT-compatible `"samsung,s5pv210-audss-clock"` and named parent clocks like `"fout_epll"` and `"sclk_audio0"`. Main risks are stringly-typed parent acquisition, global `reg_base`/`clk_data` state, and all-or-nothing cleanup if any intermediate clock registration fails.
