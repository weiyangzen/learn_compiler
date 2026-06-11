# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7986-apmixed.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-apmixed.c`
- Purpose: MT7986 `apmixedsys` PLL provider.
- Important symbols/config: Eight PLLs, all 32-bit PCW, with `clkxtal` parent; `armpll` is marked `PLL_AO`.
- Dependencies/integration: Builtin platform driver; probe allocates clock data, registers PLLs, and adds the provider.
- Risks: Similar to MT7981, visible code does not unregister PLLs on provider-registration failure.
- Study notes: Structurally almost identical to MT7981 apmixed, differing mainly in register offsets and enable masks.
