# Research: sources/bpf-next/drivers/clk/ingenic/jz4725b-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4725b-cgu.c`
- JZ4725B CGU description plus OF init; defines register offsets, PLL/divider tables, `jz4725b_cgu_clocks[]`, and `jz4725b_cgu_init()` which hands the table to the generic CGU runtime and registers PM syscore hooks.
- Integration role is purely declarative, covering external clocks, core/bus dividers, peripheral mux/div/gate clocks, RTC selection, and UDC PHY; notable risks/study notes are the explicit “not sure” parent comments, the comment claiming `EXT512` behaves like `/256`, and the single static `cgu` pointer pattern reused by the family.
