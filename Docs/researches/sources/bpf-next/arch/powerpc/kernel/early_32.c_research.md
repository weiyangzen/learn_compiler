# Research: sources/bpf-next/arch/powerpc/kernel/early_32.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/early_32.c`
- Purpose: very early 32-bit boot entry before relocation completes.
- Important symbols: `early_init(unsigned long dt_ptr)`.
- Dependencies: relocation-aware access via `PTRRELOC`, kernel virtual base `kernstart_virt_addr`, `identify_cpu()`, and `apply_feature_fixups()`.
- Integration role: zeroes BSS when appropriate, identifies the CPU from `PVR`, applies alternative code fixups, and returns the relocated kernel virtual address base for subsequent startup code.
- Risks/study notes: comments explicitly warn that static data access must be relocation-safe here; `dt_ptr` is unused in the visible function body.
