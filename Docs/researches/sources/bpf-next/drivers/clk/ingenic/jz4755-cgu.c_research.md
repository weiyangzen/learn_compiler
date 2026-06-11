# Research: sources/bpf-next/drivers/clk/ingenic/jz4755-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4755-cgu.c`
- JZ4755 clock table, explicitly “heavily based on JZ4725b”; adds `ext half`, split `h0clk/h1clk`, TVE, more gate-only engines, and simple-mfd-oriented comments on probing children from the CGU node.
- Integration role is another descriptor pack for `cgu.c`; study notes are the mix of SoC-specific muxing and several “not sure” parent annotations, plus the absence of the critical-clock comments/flags seen in some earlier SoC files, which makes correct consumer usage more important.
