# Research: sources/bpf-next/include/net/af_unix.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/af_unix.h`
- Purpose: internal AF_UNIX socket definitions beyond the public `sockaddr_un` ABI.
- Important symbols: optional `unix_get_socket()`, `struct unix_address`, `struct scm_stat`, `struct unix_sock`, and convenience macros like `unix_sk()`, `unix_peer()`, and state-lock wrappers.
- Configuration gate: `unix_get_socket()` is a stub returning `NULL` when `CONFIG_UNIX` is disabled.
- Integration role: provides the internal per-socket state used by AF_UNIX implementation: pathname/bind state, peer/listener linkage, SCM fd accounting, wait queues, and optional OOB support.
- Risks: `struct unix_sock` interleaves generic `struct sock` with AF_UNIX-specific locking (`iolock`, `bindlock`, `lock`) and peer/listener pointers; concurrency and peer lifetime management are the core hazards.
- Study notes: the comment that `sk` must be first is critical for casting/container patterns; OOB handling is conditional on `CONFIG_AF_UNIX_OOB`.
