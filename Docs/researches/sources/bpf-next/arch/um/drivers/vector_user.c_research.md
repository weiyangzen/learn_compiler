# Research: sources/bpf-next/arch/um/drivers/vector_user.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vector_user.c`
- Purpose: user-space side of UML “vector” networking transports. It parses `key=value,...` interface specs, opens transport-specific FDs, wraps batched/socket I/O, and optionally installs classic BPF socket filters.
- Important symbols: `uml_parse_vector_ifspec()`, `uml_vector_fetch_arg()`, `uml_vector_user_open()`, transport initializers for `raw`/`tap`/`hybrid`/`gre`/`l2tpv3`/`bess`/`fd`/`vde`, plus `uml_vector_{sendmsg,recvmsg,writev,sendmmsg,recvmmsg}` and BPF helpers.
- Dependencies/integration: uses UML OS shims (`os_*`, `run_helper`, `uml_kmalloc`), Linux networking APIs (`AF_PACKET`, `TUNSETIFF`, `PACKET_VNET_HDR`, classic `SO_ATTACH_FILTER`), and transport name macros from `vector_user.h`.
- Risks/study notes: parser mutates the input buffer in place and never bounds-checks `numargs` against `MAXVARGS`; `user_init_socket_fds()` builds `srchints` but mistakenly calls `getaddrinfo()` with `dsthints` for the source too; several cleanup paths log stale `err` values or close caller-supplied FDs, so ownership/error semantics deserve close review.
