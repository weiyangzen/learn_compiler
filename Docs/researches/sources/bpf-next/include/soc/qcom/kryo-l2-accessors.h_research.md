# Research: sources/bpf-next/include/soc/qcom/kryo-l2-accessors.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/kryo-l2-accessors.h`
- Purpose: declares indirect register access helpers for Kryo L2 cache/control registers.
- Important symbols: `kryo_l2_set_indirect_reg()` and `kryo_l2_get_indirect_reg()`.
- Dependencies: none included here; plain `u64` types assume prior type visibility in includers or global kernel context.
- Integration role: low-level architecture/platform support hook for code needing access to implementation-specific Kryo L2 registers.
- Risks: no context, locking, or ordering semantics are documented here; callers must know when indirect access is safe.
- Study notes: purely ABI surface; useful only together with architecture-specific implementation and caller sites.
