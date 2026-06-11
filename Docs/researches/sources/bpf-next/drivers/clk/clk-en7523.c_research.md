# Research: sources/bpf-next/drivers/clk/clk-en7523.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-en7523.c`
- Purpose: Airoha/EcoNet EN7523/EN7581/EN751221 clock and reset controller driver, mixing read-only fixed-rate clock derivation with PCIe control sequencing and reset-controller registration.
- Important symbols/config: `struct en_clk_desc` encodes base-rate selection and divider fields; SoC-specific clock description tables (`en7523_base_clks`, `en7581_base_clks`) and reset maps (`en7523_rst_map`, `en7581_rst_map`, `en751221_rst_map`) drive most behavior; `en7523_register_pcie_clk()` builds a custom gate-like clock with SoC-specific `pcie_ops`.
- Dependencies/integration/risk/study notes: depends on DT binding enums for clock/reset IDs, raw MMIO or syscon regmap reads, and reset-controller framework. Risks include rates being snapshots from boot configuration rather than mutable clocks, PCIe enable sequences being register-timing sensitive and SoC-specific, and `idx_map`-based reset translation requiring enum tables to stay exactly aligned with binding indices.
