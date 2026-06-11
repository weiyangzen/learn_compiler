# Research: sources/bpf-next/include/linux/splice.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/splice.h`
- Purpose / key symbols / deps: VFS splice API surface. Defines userspace flags (`SPLICE_F_*`), data-carrier structs `splice_desc`, `partial_page`, `splice_pipe_desc`, actor typedefs, and function prototypes for pipe/file/socket splice paths and dynamic pipe sizing. Depends on pipe internals via `pipe_fs_i.h`.
- Integration / risks / study notes: this is the common contract between generic splice helpers and filesystem/socket actors. Risks visible here are flag interpretation subtleties (`NONBLOCK` only covers pipe splicing, not necessarily endpoint blocking), ownership/lifetime of page arrays in `splice_pipe_desc`, and callback-driven EOF/wakeup behavior.
