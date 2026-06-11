# Research: sources/bpf-next/arch/csky/mm/ioremap.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/ioremap.c`
Implements `phys_mem_access_prot()` for `/dev/mem`-style mappings. Invalid PFNs become noncached; valid PFNs with `O_SYNC` get writecombine; otherwise `vma_prot` is preserved. It integrates with generic ioremap/device-memory access policy.
