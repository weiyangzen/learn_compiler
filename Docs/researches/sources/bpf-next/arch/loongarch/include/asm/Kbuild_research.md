# Research: sources/bpf-next/arch/loongarch/include/asm/Kbuild

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/Kbuild`
Purpose: header export/generation map. Key items: exports syscall tables, generates `orc_hash.h`, and marks several headers as generic aliases (`mcs_spinlock.h`, `parport.h`, `user.h`, etc.). Integration: shapes installed/generated asm headers. Risks/study: ORC unwinder support depends on this generated header path.
