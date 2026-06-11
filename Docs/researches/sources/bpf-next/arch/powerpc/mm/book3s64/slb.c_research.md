# Research: sources/bpf-next/arch/powerpc/mm/book3s64/slb.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/slb.c`
- Purpose: Segment Lookaside Buffer management for Book3S-64 hash MMU: bolted entries, SLB fault handling, context-switch flushing, preload caching, and shadow save/restore.
- Important symbols/config: `switch_slb()`, `slb_initialize()`, `slb_insert_entry()`, `slb_allocate_kernel()`, `slb_allocate_user()`, raw handler `do_slb_fault`. Boot params `stress_slb` and `no_slb_preload` become static keys.
- Dependencies/integration: depends on PACA shadow/cache fields, segment-size/page-size encodings, slice-based user page-size selection, and interrupt context constraints. Kernel/user SLB misses feed directly into fault handling and context switching.
- Risks: many paths run with hard IRQs disabled or in raw interrupt context and must avoid touching unbolted memory. Bitmap/cache state can drift from hardware if bolted/non-bolted replacement rules change.
- Study notes: the file is half “shadow bookkeeping” and half “fault-time allocation.” The comments around `switch_slb()` and `do_slb_fault()` are the best map for what is safe in each execution mode.
