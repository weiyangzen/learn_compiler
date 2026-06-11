# Research: sources/bpf-next/drivers/clk/clk-versaclock5.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-versaclock5.c`
- Purpose: I2C/regmap clock driver for IDT/Renesas VersaClock 5 and VersaClock 6E devices, building a hierarchy of input mux, optional XTAL doubler, PFD, fractional PLL, fractional output dividers (FODs), and output mux/buffer clocks.
- Important symbols/configuration: `vc5_chip_info` describes model-specific FOD/output counts, VCO max, and feature flags (`VC5_HAS_INTERNAL_XTAL`, `VC5_HAS_PFD_FREQ_DBL`, `VC5_HAS_BYPASS_SYNC_BIT`); output electrical configuration is assembled into `vc5_out_data.{clk_output_cfg0,clk_output_cfg0_mask}` from DT child nodes `OUTn` with `idt,mode`, `idt,voltage-microvolt`, `idt,slew-percent`; `idt,xtal-load-femtofarads` is converted by `vc5_map_cap_value()`.
- Dependencies/integration: depends on `dt-bindings/clock/versaclock.h`, `regmap`, `clk-provider`, DT/ACPI-style parent clocks `"xin"` and `"clkin"`, and publishes per-output clocks with `of_clk_add_hw_provider`; PM suspend/resume uses regcache-only + sync.
- Risks: `vc5->clk_out[0].num = idx` reuses the last FOD-loop `idx`, so OUT0 may point at the wrong hardware output register; sparse-output models look unsafe because `idx = vc5_map_index_to_output(...)` is later used as an array index (`vc5->clk_fod[idx]`) even though `clk_fod[]` is packed by logical FOD count, creating a likely out-of-bounds access for models like `5p49v5933`; FOD programming depends on an undocumented global-reset toggle sequence, so silicon behavior is partly empirical.
- Study notes: PLL uses 12 integer + 24 fractional bits; FOD uses 12 integer + 30 fractional bits and is fed by `VCO/2`; `vc5_clk_out_prepare()` optionally sets a reserved “bypass sync” bit to avoid disturbing already-running outputs, which is a notable integration safeguard for shared clock chips.
