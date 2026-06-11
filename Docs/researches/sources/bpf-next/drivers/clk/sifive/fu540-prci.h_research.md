# Research: sources/bpf-next/drivers/clk/sifive/fu540-prci.h

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/fu540-prci.h`
Defines FU540-specific PRCI clock metadata layered on top of the generic SiFive PRCI framework. Key symbols are three `__prci_wrpll_data` instances, `clk_ops` sets for writable/read-only WRPLLs and `tlclk`, the `__prci_init_clocks_fu540[]` table, and the exported `prci_clk_fu540` descriptor. It depends on offsets/macros from `sifive-prci.h` and functions implemented in `sifive-prci.c`; the integration role is SoC-specific description only. Study note: only `corepll` and `gemgxlpll` are writable/enableable here, while `ddrpll` is read-only in CCF.
