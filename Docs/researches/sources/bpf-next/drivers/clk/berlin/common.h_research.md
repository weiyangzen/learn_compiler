# Research: sources/bpf-next/drivers/clk/berlin/common.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/common.h`
- Purpose: tiny shared header for Berlin SoC registration files.
- Important symbols/configuration: `struct berlin2_gate_data` with `name`, `parent_name`, `bit_idx`, and `flags`.
- Dependencies: basic kernel types from includers.
- Integration role: common table entry type used by `bg2.c` and `bg2q.c` when bulk-registering simple gate clocks.
- Risks: none beyond descriptor correctness.
- Study notes: small but clarifies how Berlin SoC files separate complex divider cells from plain gate-only leaves.
