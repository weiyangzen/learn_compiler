# Research: sources/bpf-next/fs/backing-file.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/backing-file.c`
- Purpose: shared helpers for stackable filesystems to open and operate on “backing” files under alternate creds while preserving the user-visible path.
- Key symbols: `backing_file_open()`, `backing_tmpfile_open()`, `backing_file_read_iter()/write_iter()`, `backing_file_splice_read()/splice_write()`, `backing_file_mmap()`, `struct backing_aio`, `backing_aio_*`, `backing_aio_cachep`.
- Dependencies/integration: depends on `alloc_empty_backing_file()`, `backing_file_set_user_path()`, VFS read/write/splice/mmap helpers, credential scoping via `scoped_with_creds`, and DIO completion workqueues from `super_block`.
- Risks/study notes: async I/O path is the interesting part: cloned `kiocb`, refcounted wrapper object, and deferred completion to `s_dio_done_wq` for serialized metadata updates; callers must supply a valid `backing_file_ctx` with callbacks that tolerate completion from workqueue context.
