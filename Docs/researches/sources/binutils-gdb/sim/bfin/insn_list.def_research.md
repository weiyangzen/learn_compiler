# Research: sources/binutils-gdb/sim/bfin/insn_list.def

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/insn_list.def`
- Purpose: X-macro list of Blackfin instruction classes/groups.
- Important symbols: each `I(...)` entry becomes data elsewhere; `machs.c` uses it to build `bfin_insn_name()`.
- Integration role: central shared enumeration source for instruction profiling/tracing names without duplicating the list in multiple translation units.
- Risks: ordering is ABI-like for any code indexing instruction-class arrays; spelling oddities like `psedoDEBUG`/`psedodbg_assert` are part of the stable list and must match all consumers.
- Study notes: this is group-level classification, not per-opcode enumeration.
