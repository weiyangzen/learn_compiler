# Research: sources/binutils-gdb/sim/common/cgen-engine.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-engine.h`
- Purpose: macro-heavy engine contract for CGEN-generated semantics, covering extraction, semantic function types, branch control, and descriptor layout.
- Important symbols/config: extraction macros `EXTRACT_*`; `SEMANTIC_FN`; semantic dispatch union `union sem`; branch macros `SEM_BRANCH_*`; runtime descriptor `struct idesc`.
- Dependencies/integration: consumed by generated decode/semantics and by runtime main loops; behavior varies with compile-time knobs like `WITH_SCACHE`, `WITH_SEM_SWITCH_*`, `WITH_PARALLEL_*`.
- Risks: correctness is highly configuration-sensitive; many code paths exist only under particular build flags, so low-coverage combinations can hide bugs.
- Study notes: this header explains why generated semantic code looks macro-driven and why the same architecture can support multiple execution engines.
