# Research: sources/bpf-next/drivers/clk/sifive/fu740-prci.h

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/fu740-prci.h`
Provides FU740-specific PRCI clock descriptions, expanding the FU540 model with DVFS core PLL, HFP clock PLL, CLTX PLL, divided PCLK, and a dedicated PCIe auxiliary clock. Important data are the `__prci_wrpll_data` records with bypass callbacks, multiple `clk_ops` variants, the `__prci_init_clocks_fu740[]` array, and `prci_clk_fu740`. It integrates into the generic PRCI probe via `of_match` data; major study point is how downstream mux/bypass behavior differs per PLL instance.
