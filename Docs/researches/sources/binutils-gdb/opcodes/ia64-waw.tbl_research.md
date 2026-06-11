# Research: sources/binutils-gdb/opcodes/ia64-waw.tbl

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-waw.tbl`
- Purpose: tabular WAW dependency specification for IA-64 resources and instruction classes.
- Important symbols/config:
  - Same four-column structure as `ia64-raw.tbl`, but both actor columns are writers.
  - Covers many of the same resource families: ALAT, AR/CR/PR/PSR subsets, TLB/cache abstractions, registers, and `memory`.
  - Semantics use `none`, `impliedF`, `SC`, and architecture-specific notes.
- Dependencies:
  - Same table-generation and mnemonic/class vocabulary dependencies as the RAW table.
- Integration role:
  - Supplies write-after-write hazard information for scheduler/dependency modeling.
  - Complements RAW and WAR data to form a fuller resource-conflict model.
- Risks:
  - Similar parsing/maintainability concerns to `ia64-raw.tbl`.
  - Near-duplicate resource coverage across RAW/WAW increases drift risk if one table is updated without the other.
- Study notes:
  - Compare with `ia64-raw.tbl` resource-by-resource; many rows mirror each other with different hazard semantics.
  - The `IC:` class system is again central to keeping the table compact.
