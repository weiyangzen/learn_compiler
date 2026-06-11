# Research: sources/bpf-next/drivers/tee/optee/protmem.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/protmem.c`
- Purpose/integration: Implements dynamic protected-memory pool management on top of OP-TEE protected-memory commands and `gen_pool`, exposing a `tee_protmem_pool` to the TEE core.
- Key symbols/risks/study notes: `optee_protmem_dyn_pool`, `init_dyn_protmem()`, `get_protmem_config()`, and `optee_protmem_alloc_dyn_pool()` negotiate requirements, lend memory, and suballocate physically protected regions. Risks are around refcounted lazy init/teardown, `min_size / PAGE_SIZE` truncation assumptions, and the explicit TODO that the kernel mapping should be unmapped before lending.
