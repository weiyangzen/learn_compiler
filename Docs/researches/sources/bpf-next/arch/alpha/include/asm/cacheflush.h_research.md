# Research: sources/bpf-next/arch/alpha/include/asm/cacheflush.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/cacheflush.h`
- Purpose: Alpha instruction-cache flush semantics for kernel/module and userspace contexts.
- Important symbols/config: `flush_icache_range`, SMP vs UP behavior (`imb` vs `smp_imb`), `flush_icache_user_page`, `flush_icache_pages`, `__load_new_mm_context`.
- Dependencies: `<linux/mm.h>`, `<linux/sched.h>` on UP, generic cacheflush header.
- Integration role: provides arch hooks used after module text updates, ptrace breakpoint writes, and executable page modifications.
- Risks: comments explicitly warn the kernel-range flush is overkill for userspace; userspace flushing relies on ASN/mm-context semantics rather than line-by-line invalidation.
- Study notes: understanding Alpha’s ASN-tagged icache is key to reading why userspace icache flushing is implemented via context reload.
