# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/coredump.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/coredump.c`
- Purpose: contributes SPU-specific ELF notes to process coredumps by iterating open `spufs` context directories.
- Important symbols: `spufs_ctx_note_size()`, `coredump_next_context()`, `spufs_coredump_extra_notes_size()`, `spufs_coredump_extra_notes_write()`, and `spufs_arch_write_note()`.
- Dependencies/config: depends on `spufs_context_fops`, `iterate_fd`, `spufs_coredump_read[]`, and saved-state acquisition.
- Integration role: serializes exposed SPU pseudo-files into ELF `NT_SPU` notes without reopening files from userspace paths.
- Risks: iteration walks current task file descriptors only; note-writing uses fixed stack buffers for formatted names and stringified scalar values; error paths may stop at the first failing context/note.
- Study notes: `spufs_coredump_read[]` in `file.c` defines what becomes dumpable. This file is plumbing around that table.
