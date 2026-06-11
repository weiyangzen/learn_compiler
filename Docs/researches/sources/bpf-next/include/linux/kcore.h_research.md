# Research: sources/bpf-next/include/linux/kcore.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kcore.h`
- Purpose: declarations for `/proc/kcore` segment registration and memory classification.
- Important symbols: `enum kcore_type`, `struct kcore_list`, `kclist_add()`, `register_mem_pfn_is_ram()`.
- Dependencies: list infrastructure and `CONFIG_PROC_KCORE`.
- Integration role: lets subsystems contribute memory ranges to the synthetic ELF core image exported by `/proc/kcore`.
- Risks: with `CONFIG_PROC_KCORE` off, registration becomes a no-op, so code must not rely on side effects.
- Study notes: `kcore_list.type` classifies region semantics (`TEXT`, `VMALLOC`, `RAM`, etc.), which is relevant for dump consumers.
