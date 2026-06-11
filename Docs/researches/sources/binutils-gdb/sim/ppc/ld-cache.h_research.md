# Research: sources/binutils-gdb/sim/ppc/ld-cache.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-cache.h`
- Purpose: cache-rule data model and API for the instruction generator.
- Important symbols: `cache_rule_type` (`scratch`, `cache`, `compute`) and `cache_table` linked-list nodes with field name, derived name, type, expression, and source `table_entry`.
- Integration role: shared contract between loaders and code generators.
- Risks/study notes: comments define the semantic meaning of each rule type across icache fill vs semantic execution, which is necessary context when reading generated decode/semantic code.
