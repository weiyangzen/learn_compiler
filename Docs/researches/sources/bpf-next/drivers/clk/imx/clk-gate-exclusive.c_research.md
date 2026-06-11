# Research: sources/bpf-next/drivers/clk/imx/clk-gate-exclusive.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-gate-exclusive.c`
Purpose: gate subclass that refuses enable if any mutually exclusive gate bit in the same register is already active. `exclusive_mask` encodes the conflict set.
Dependencies/integration: thin wrapper around generic `clk_gate_ops`, serialized only by the underlying register access. Used when hardware exposes multiple alternate outputs sharing resources.
Risks/study notes: the exclusivity check is a plain register snapshot before enabling, so it guards software races poorly if some other agent changes the register concurrently. Disabling is identical to a normal gate.
