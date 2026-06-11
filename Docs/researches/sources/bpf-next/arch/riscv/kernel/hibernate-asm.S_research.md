# Research: sources/bpf-next/arch/riscv/kernel/hibernate-asm.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/hibernate-asm.S`
- Purpose: low-level resume/restore assembly for hibernation image restoration.
- Important symbols: `__hibernate_cpu_resume`, `hibernate_restore_image`, `hibernate_core_restore_code`.
- Dependencies: saved SATP values, page-copy macro, suspend context restore helpers, exported globals from `hibernate.c`.
- Integration role: executes from safe memory while original image pages are being copied back over the live kernel.
- Risks: self-relocation assumptions are strict; restore code must run from a page that will not be overwritten mid-copy.
- Study notes: restore flow switches to temporary page tables, copies each page from the PBE list, then jumps to `__hibernate_cpu_resume()` to restore CPU state.
