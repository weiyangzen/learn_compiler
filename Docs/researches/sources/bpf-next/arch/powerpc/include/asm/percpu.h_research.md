# Research: sources/bpf-next/arch/powerpc/include/asm/percpu.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/percpu.h`
- Purpose: PowerPC override for per-CPU offset handling, using PACA on PPC64.
- Important symbols/config: `__my_cpu_offset` from `local_paca->data_offset` under SMP, static-key `percpu_first_chunk_is_paged`, then inclusion of generic percpu support.
- Dependencies/integration: ties generic per-cpu infrastructure to the PPC64 PACA model and first-chunk allocation mode.
- Risks/study notes: this header is deceptively small but fundamental; wrong PACA setup breaks all per-cpu access on PPC64.
