# Research: sources/bpf-next/drivers/clk/sifive/sifive-prci.h

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/sifive-prci.h`
Declares PRCI register layout, per-device/per-clock structs, and the external interfaces used by the PRCI driver and SoC descriptor headers. Important symbols are the many `PRCI_*` offsets/masks, `struct __prci_data`, `struct __prci_wrpll_data`, `struct __prci_clock`, `struct prci_clk_desc`, and prototypes for WRPLL, mux, and PCIe aux helpers. It is both ABI and documentation for the generic PRCI implementation; study should focus on the relationship between `cfg0/cfg1` offsets, bypass callbacks, and the embedded `clk_hw`.
