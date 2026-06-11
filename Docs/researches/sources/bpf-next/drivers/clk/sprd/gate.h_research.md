# Research: sources/bpf-next/drivers/clk/sprd/gate.h

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/gate.h`
- Purpose: gate clock structures, flags, and macro constructors.
- Important symbols/config: `struct sprd_gate`; custom flag `SPRD_GATE_NON_AON`; extensive macro families for normal/set-clear gates, PLL gates, HW-parent variants, FW-name variants, and optional enable delays.
- Dependencies: `common.h`.
- Integration role: the macro layer is what makes the SoC files mostly declarative despite very large clock inventories.
- Risks: two different flag namespaces are packed into `sprd_gate->flags`, so callers must supply the right combination; macro sprawl raises audit cost.
- Study notes: choose `_HW`, `_FW_NAME`, or plain variants based on whether the parent is another local `clk_hw`, a firmware-provided name, or a simple string.
