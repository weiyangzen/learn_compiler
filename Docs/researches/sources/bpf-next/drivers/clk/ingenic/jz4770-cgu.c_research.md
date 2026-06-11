# Research: sources/bpf-next/drivers/clk/ingenic/jz4770-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4770-cgu.c`
- JZ4770 clock table with dual PLLs, more split bus domains, multimedia clocks, and a custom `uhc_phy` clock implemented by `jz4770_uhc_phy_ops` directly toggling `OPCR`/`USBPCR1`.
- Integration role is again descriptor-driven registration, but custom clocks now depend on a file-global `cgu` pointer; study notes are the `C1CLK` gate using `OPCR` semantics rather than a normal clock gate, the `TODO` on PLL1 dependency, and the need to track which gates are true hardware gates versus side-effect control bits.
