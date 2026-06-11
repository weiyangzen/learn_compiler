# Research: sources/bpf-next/fs/ocfs2/aops.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/aops.h`
Public header for the file I/O layer, exposing buffer/folio mapping helpers, nolock write entrypoints, inline-data helpers, and `ocfs2_get_block()`. Important configuration/API pieces are `ocfs2_write_type_t` and the `ocfs2_iocb_*` macros that store RW lock state in `kiocb->private` bits. It ties callers in `file.c`/MM/DIO paths to the implementation in `aops.c`; the main risk is that the `iocb->private` bit protocol is non-obvious and easy to misuse or break if other code assumes normal pointer semantics. Study notes: treat this header as the contract for write-begin/write-end and DIO completion coordination.
