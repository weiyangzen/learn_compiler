# Research: sources/bpf-next/include/uapi/linux/io_uring/zcrx.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/io_uring/zcrx.h`
- Purpose: zero-copy receive extension ABI for io_uring.
- Important symbols: refill/completion entries `io_uring_zcrx_rqe`, `...cqe`; area encoding macros `IORING_ZCRX_AREA_SHIFT/MASK`; `io_uring_zcrx_offsets`; area registration `io_uring_zcrx_area_reg`; interface queue registration `io_uring_zcrx_ifq_reg`; control enum `zcrx_ctrl_op` and `zcrx_ctrl`.
- Dependencies/integration: used by `io_uring.h` setup/register/query paths and memory-region support.
- Risks: offset upper bits encode area ID; callers must mask correctly. Registration supports import/nodev modes and dmabuf-backed areas, so behavior differs substantially by flags and kernel support.
- Study notes: conceptual pieces are memory areas, refill queue, NIC RX queue binding, and control/export operations.
