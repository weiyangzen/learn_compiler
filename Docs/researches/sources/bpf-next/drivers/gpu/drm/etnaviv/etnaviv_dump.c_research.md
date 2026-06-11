# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.c`
- Purpose: devcoredump generation for GPU hangs/failures, capturing registers, MMU state, ring/cmd buffers, and active BO contents.
- Important symbols/configuration: module param `dump_core`; dump layout helpers `etnaviv_core_dump_header()`, `..._registers()`, `..._mmu()`, `..._mem()`; top-level `etnaviv_core_dump()`.
- Dependencies: devcoredump, MMU dump helpers, GEM page/vmap access, scheduler submit object, state register headers.
- Integration role: postmortem diagnostics path for etnaviv GPU failures.
- Risks: dump is one-shot unless manually re-armed by rewriting `dump_core`; large dumps allocate with `__vmalloc(GFP_NOWAIT)` and may fail under pressure. BO copying depends on page/vmap availability at dump time.
- Study notes: object headers carry type, file offsets/sizes, optional IOVA, and BOMAP metadata; the file ends with an `ETDUMP_BUF_END` marker.
