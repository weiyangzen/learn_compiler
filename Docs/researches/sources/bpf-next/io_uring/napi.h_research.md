# Research: sources/bpf-next/io_uring/napi.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/napi.h`
Header for optional NAPI support, with both real and stub implementations depending on `CONFIG_NET_RX_BUSY_POLL`. Important interfaces are init/free, register/unregister, busy-loop entrypoints, `io_napi_add()`, and the inline `io_napi()` predicate. Dependencies include networking types and socket extraction from `req->file`. Integration role is keeping higher-level wait and network opcode code mostly configuration-agnostic. Risks are low in the header, but `io_napi_add()` only tracks sockets when mode is dynamic, which is easy to miss when reading call sites. Study notes: the stub section is useful for understanding what functionality disappears on kernels without busy-poll support.
