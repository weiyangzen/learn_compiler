# Research: sources/bpf-next/io_uring/rsrc.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/rsrc.c`
- Purpose: manages registered files/buffers, memory accounting, fixed-buffer import, buffer cloning, and runtime resource updates.
- Important symbols: memory accounting (`io_account_mem`, `io_unaccount_mem`), node/cache helpers (`io_rsrc_node_alloc`, `io_rsrc_cache_init`), registration/update APIs (`io_sqe_files_register`, `io_sqe_buffers_register`, `io_register_rsrc*`, `io_files_update*`), fixed-buffer import (`io_import_reg_buf`, `io_import_reg_vec`), clone path (`io_register_clone_buffers`), and kernel-bvec registration for `io_uring_cmd`.
- Dependencies/integration: ties into file table management, user page pinning, iov/bvec iter setup, fixed-fd installation from `openclose.c`, ring registration opcodes from `register.c`, and request buffer selection/import paths in `rw.c` and `uring_cmd.c`.
- Risks/study notes: this is a high-risk ownership file: page pinning/accounting, compound-folio coalescing, shared buffer refcounts across rings, sparse registration semantics, and index-alloc update behavior all need careful tracing; buffer cloning only allows shared accounting when `ctx->user` and `mm_account` match.
