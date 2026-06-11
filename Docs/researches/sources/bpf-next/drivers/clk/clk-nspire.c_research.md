# Research: sources/bpf-next/drivers/clk/clk-nspire.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-nspire.c`
- Purpose: early-boot OF clock setup for TI-Nspire platforms, deriving a base clock and AHB divider from one MMIO register.
- Key symbols/config: `struct nspire_clk_info`, `EXTRACT()`, and the two decode helpers `nspire_clkinfo_cx()` / `nspire_clkinfo_classic()` implement different bitfield formulas; `CLK_OF_DECLARE()` binds both base-clock and AHB-divider providers.
- Dependencies/integration/risks: uses `of_iomap()`, `of_clk_get_parent_name()`, and fixed-rate/fixed-factor clock registration only; no runtime driver/remove path exists; the `CX_UNKNOWN` multiplier is opaque and worth checking against hardware docs when validating derived rates.
