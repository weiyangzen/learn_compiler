# Research: sources/bpf-next/drivers/clk/ingenic/pm.h

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/pm.h`
- Tiny interface header with a forward declaration of `struct ingenic_cgu` and the `ingenic_cgu_register_syscore()` prototype.
- Its role is just to decouple SoC tables from the PM implementation; the single interesting study note is that the apparently harmless API hides global state in `pm.c`.
