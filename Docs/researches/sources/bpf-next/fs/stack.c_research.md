# Research: sources/bpf-next/fs/stack.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/stack.c`
- Purpose: generic VFS helpers for stackable filesystems to copy inode size and attributes from a lower inode.
- Important symbols: `fsstack_copy_inode_size()`, `fsstack_copy_attr_all()`.
- Dependencies: inode locking, size/i_blocks accessors, export symbols.
- Integration role: no direct SquashFS-specific linkage is visible here; this is generic fs infrastructure in the same repository subset.
- Risks: 32-bit lock commentary is the main point: helpers intentionally protect torn reads/writes of `i_size` and `i_blocks`.
- Study notes: useful reference for how VFS expects inode field copying to handle SMP/preemption corner cases.
