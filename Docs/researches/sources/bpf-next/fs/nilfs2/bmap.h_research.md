# Research: sources/bpf-next/fs/nilfs2/bmap.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nilfs2/bmap.h`
Purpose: API and core type definitions for NILFS2 block mapping. It defines the operation-table contract, persistent/in-memory bmap state, pointer-allocation helpers, dirty-state helpers, and format limits.

Important symbols/configuration: `struct nilfs_bmap_operations` is the central polymorphic interface; `struct nilfs_bmap` stores raw on-disk/root data, synchronization, ops, last-allocation hints, pointer type, state, and fanout info. Pointer type constants (`PTR_P`, `PTR_VS`, `PTR_VM`, `PTR_U`) and `NILFS_BMAP_USE_VBN` determine whether DAT translation is required. Inline helpers `nilfs_bmap_prepare/commit/abort_*_ptr` bridge block mapping to the allocator/DAT layer.

Dependencies/integration: includes allocator and DAT headers, showing bmap is a thin layer over persistent pointer allocation. It also depends on on-disk NILFS types from `<linux/nilfs2_ondisk.h>` for `nilfs_binfo` and `nilfs_inode`.

Risks: many semantics are encoded in small flags and inline helpers. `b_last_allocated_ptr` uses `NILFS_BMAP_NEW_PTR_INIT` as a tagged state, not just a raw pointer. The raw/root union in `b_u` means code must know when it is interpreting flags versus on-disk mapping words. The wrapper helpers assume correct DAT presence based on pointer type; misuse would corrupt address translation.

Study notes: learn the type/flag model here before diving into `bmap.c`. In particular, distinguish physical pointers from virtual single-version and multi-version pointers, because that drives most downstream behavior.
