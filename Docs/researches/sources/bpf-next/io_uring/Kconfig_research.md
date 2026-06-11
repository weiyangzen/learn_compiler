# Research: sources/bpf-next/io_uring/Kconfig

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/Kconfig`
- Purpose: config switches for optional io_uring subfeatures.
- Important symbols/config: `IO_URING_ZCRX`, `IO_URING_BPF`, and `IO_URING_BPF_OPS`, each `def_bool y` but gated by feature dependencies like `PAGE_POOL`, `INET`, `NET_RX_BUSY_POLL`, `BPF_JIT`, and `DEBUG_INFO_BTF`.
- Integration: controls whether corresponding compilation units from `io_uring/Makefile` are built and whether related APIs in headers are live.
