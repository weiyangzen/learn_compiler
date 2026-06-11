# Research: sources/bpf-next/drivers/clk/sifive/sifive-prci.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/sifive-prci.c`
Implements the generic SiFive PRCI driver: raw MMIO helpers, WRPLL config pack/unpack/read/write, CCF rate/enable hooks, mux-control helpers, PCIe aux control, clock registration, reset-controller registration, and platform probe. Key functions are `sifive_prci_wrpll_*`, `sifive_prci_clock_enable/disable`, `sifive_prci_tlclksel_recalc_rate()`, `sifive_prci_hfpclkplldiv_recalc_rate()`, `__prci_register_clocks()`, and `sifive_prci_probe()`. Dependencies include the Analog Bits WRPLL library, per-SoC descriptors from `fu540-prci.h`/`fu740-prci.h`, CCF, reset-simple, and DT matching; integration role is the runtime engine behind those descriptors. Risks are minimal locking/isolation around shared PRCI registers, no explicit lock-status polling after WRPLL writes beyond `udelay()`, and a hard requirement that DT expose exactly two parents.
