# Research: sources/bpf-next/arch/powerpc/include/asm/paca.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/paca.h`
- Purpose: definition of the per-CPU area (`paca_struct`) for PPC64.
- Important symbols/config: `local_paca` register binding in `r13`, `get_paca()`, and a large `struct paca_struct` containing exception save areas, MMU/TLB state, current task pointers, idle/KVM/HMI/MCE/accounting fields, per-cpu offsets, and stack pointers.
- Dependencies/integration: central to PPC64 low-level asm, exception entry, per-cpu data, MMU context switching, KVM, machine-check handling, and paravirt.
- Risks/study notes: layout is performance- and asm-sensitive; comments call out cacheline placement and fields that must remain adjacent/aligned for lock code or exception handlers.
