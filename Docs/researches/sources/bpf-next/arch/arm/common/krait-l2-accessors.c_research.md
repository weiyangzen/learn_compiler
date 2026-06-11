# Research: sources/bpf-next/arch/arm/common/krait-l2-accessors.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/krait-l2-accessors.c`
Purpose: Safe serialized accessors for Qualcomm Krait L2 indirect registers.

Important symbols/configuration: Exported `krait_set_l2_indirect_reg()` and `krait_get_l2_indirect_reg()` use CP15 `l2cpselr`/`l2cpdr` accesses wrapped by `raw_spin_lock_irqsave()` and `isb()` barriers.

Dependencies/integration: Exposed via `<asm/krait-l2-accessors.h>` to platform/cache code that needs indirect L2 programming.

Risks/study notes: Low-level coprocessor register access must stay serialized across CPUs; removing the raw spinlock or barriers would risk torn programming or stale reads.
