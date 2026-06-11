# Research: sources/bpf-next/io_uring/zcrx.h

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/io_uring/zcrx.h`
- Purpose: declares the private io_uring zero-copy RX state and public entry points used by the rest of io_uring.
- Important symbols/config: `ZCRX_SUPPORTED_REG_FLAGS`, `ZCRX_FEATURES`; structs `io_zcrx_mem`, `io_zcrx_area`, `zcrx_rq`, `io_zcrx_ifq`; `CONFIG_IO_URING_ZCRX` gates real implementations versus `-EOPNOTSUPP` stubs.
- Dependencies: pulls in io_uring types, dma-buf types, socket types, page-pool types, and netdevice tracker support.
- Integration role: this header is the contract between generic io_uring code and the zcrx implementation, including registration, teardown, receive, control, and mapped-region lookup.
- Risks: ABI-facing behavior is compile-time feature dependent; structure layout packs concurrency-sensitive fields like `rq` and `pp_lock`, so callers must follow the implementation’s locking/refcount assumptions.
- Study notes: use this as the map for the implementation in `zcrx.c`; especially note that `user_refs` and `refs` are distinct, with the former tracking userspace-visible holders.
