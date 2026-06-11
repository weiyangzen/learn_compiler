# Research: sources/bpf-next/arch/riscv/kernel/crash_dump.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/crash_dump.c`
- Purpose: reads old kernel memory pages for crash dump extraction.
- Important symbols: `copy_oldmem_page()`.
- Dependencies: `memremap()/memunmap()`, `copy_to_iter()`, PFN-to-phys translation.
- Integration role: crash dump and `/proc/vmcore` style readers use this to copy physical pages from the old kernel image.
- Risks: maps one page at a time and trusts caller-provided `offset/csize`; no explicit bound check beyond the page-sized remap.
- Study notes: returns copied byte count, not necessarily requested size.
