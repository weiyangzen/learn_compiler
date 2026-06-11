# Research: sources/bpf-next/arch/loongarch/power/hibernate.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/power/hibernate.c`
- Purpose: high-level hibernation save/restore hooks and nosave-range reporting.
- Important symbols: `save_processor_state()`, `restore_processor_state()`, `pfn_is_nosave()`, `swsusp_arch_suspend()`, and `swsusp_arch_resume()`.
- Dependencies/integration: interacts with counter sync, FPU ownership, CSR save/restore, nosave linker sections, PCI wakeup, and asm suspend/resume entrypoints.
- Risks: only saves/restores FPU if current task owns it; resume flushes all TLBs preemptively to avoid stale translations during image restore.
- Study notes: complements `hibernate_asm.S`, which handles GPR save/restore and page-copy restore loop.
