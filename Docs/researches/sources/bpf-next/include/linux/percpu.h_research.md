# Research: sources/bpf-next/include/linux/percpu.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/percpu.h`
- Top-level percpu allocator/configuration interface and boot-time first-chunk setup API.
- Important symbols include reserve/dynamic sizing constants, `struct pcpu_group_info`, `struct pcpu_alloc_info`, first-chunk setup helpers (`pcpu_setup_first_chunk`, `pcpu_embed_first_chunk`, `pcpu_page_first_chunk`), dynamic allocation APIs (`pcpu_alloc_noprof`, `alloc_percpu*`), and `free_percpu()`.
- Dependencies include alloc-tagging, preemption/SMP, PFN helpers, and the arch percpu layer from `asm/percpu.h`.
- Integration role: architecture init code chooses the initial percpu backing strategy; normal kernel code allocates typed dynamic percpu objects through these helpers.
- Risks and study notes: many sizing constants are config-dependent and shape boot memory layout. Reserved-vs-normal percpu allocation matters early in boot. `free_percpu()` is a dedicated deallocator and should not be substituted with slab/page frees.
