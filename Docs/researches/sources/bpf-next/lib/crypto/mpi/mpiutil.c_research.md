# Research: sources/bpf-next/lib/crypto/mpi/mpiutil.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpiutil.c`
Purpose: core MPI object and limb-buffer allocation, resizing, copy, and free routines. Important symbols: `mpi_alloc()`, `mpi_alloc_limb_space()`, `mpi_free_limb_space()`, `mpi_assign_limb_space()`, `mpi_resize()`, `mpi_free()`, and `mpi_copy()`. Dependencies/integration: underpins every higher-level MPI routine; uses kernel allocators including `kmalloc_obj`, `kzalloc_objs`, and `kfree_sensitive`. Risks/study notes: limb buffers are zeroed on resize but plain `mpi_alloc_limb_space()` is not; `mpi_free()` behavior depends on flags, and `mpi_copy()` clears immutable/constant flags while preserving most others.
