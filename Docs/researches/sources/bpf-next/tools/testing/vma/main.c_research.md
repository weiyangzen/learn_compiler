# Research: sources/bpf-next/tools/testing/vma/main.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/main.c`
Purpose: main VMA test binary that directly includes kernel `mm/vma_init.c`, `mm/vma_exec.c`, `mm/vma.c`, then directly includes test sources to reach static functions. Important symbols: `sysctl_max_map_count`, wrappers `merge_existing()` and `attach_vma()`, and `main()` calling `maple_tree_init()`, `vma_state_init()`, and test runners. Dependencies/integration: tightly coupled to the imported kernel sources and local harness headers; direct inclusion is the mechanism that exposes static internals to tests. Risks/study notes: ODR-style include strategy is deliberate; changing compile structure would hide static helpers and invalidate test reach.
