# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spufs.h

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spufs.h`
- Purpose: central internal header defining `spufs` data structures, ops tables, constants, helpers, and cross-file prototypes.
- Important symbols: `struct spu_context`, `struct spu_gang`, `struct spu_context_ops`, `struct spufs_inode_info`, `struct spufs_tree_descr`, `struct spufs_coredump_reader`, `spufs_wait` macro, mapping sizes, scheduler flag enums.
- Dependencies/config: pulls in kernel core types plus arch SPU/CSA/info headers; many translation units depend on this file as the internal ABI.
- Integration role: the main shared contract across filesystem, scheduler, hardware/backing ops, coredump, and runtime code.
- Risks: large mutable structs with mixed ownership rules; `spufs_wait` is a nontrivial lock-dropping macro that depends on a local `ctx` symbol and can be easy to misuse; ops table includes members not implemented in the shown backends (`dma_info_read`, `proxydma_info_read` are unused here).
- Study notes: this file is the best map of the subsystem’s state model before diving into individual source files.
