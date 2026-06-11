# Research: sources/bpf-next/drivers/clk/versatile/icst.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/icst.h`
Header for ICST math structures and constants. `struct icst_params` describes reference clock and legal divider/VCO ranges, `struct icst_vco` is the register-level tuple, and constants define ICST307/ICST525 VCO envelopes with exported lookup arrays. This is the numeric contract shared by the generic ICST wrapper and board-specific descriptors.
