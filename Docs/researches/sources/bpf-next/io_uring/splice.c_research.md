# Research: sources/bpf-next/io_uring/splice.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/splice.c`
- Purpose: implements `IORING_OP_SPLICE` and `IORING_OP_TEE`.
- Important symbols: `struct io_splice`, `__io_splice_prep()`, `io_splice_get_file()`, `io_tee()`, `io_splice()`, `io_splice_cleanup()`.
- Dependencies/integration: uses VFS splice helpers (`do_tee`, `do_splice`), normal vs fixed input-fd lookup through `filetable.h`/`rsrc.h`, and request cleanup for acquired fixed-file nodes.
- Risks/study notes: always forces async and warns on nonblocking issue; fixed-input mode bumps resource-node refs and requires cleanup; completion treats short splice/tee as failure by comparing `ret != sp->len`.
