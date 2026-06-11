# Research: sources/bpf-next/samples/kmemleak/kmemleak-test.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kmemleak/kmemleak-test.c`
- Purpose: deliberately leaks varied allocations to exercise kmemleak detection, while keeping some objects reachable until module removal.
- Key symbols: orphaned `kmalloc`, `vmalloc`, optional `files_cachep`, per-CPU allocations, and `__alloc_percpu`; `test_list` keeps ten `test_node` objects referenced until exit.
- Dependencies/integration: depends on kmemleak being enabled in the kernel; module exit only detaches list nodes, intentionally not freeing them.
- Risks/study notes: output prints raw kernel pointers with `%px`; good sample for understanding which allocations kmemleak should or should not flag over module lifetime.
