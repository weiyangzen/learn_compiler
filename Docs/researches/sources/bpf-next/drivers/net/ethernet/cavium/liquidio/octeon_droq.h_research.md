# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_droq.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_droq.h`
- Purpose: public DROQ interface and data-structure header.
- Important symbols: `struct octeon_droq_desc`, `struct octeon_droq_info`, `struct octeon_recv_buffer`, `struct oct_droq_stats`, `struct octeon_recv_pkt`, `struct octeon_recv_info`, `struct octeon_droq_ops`, `struct octeon_droq`, and the exported DROQ APIs.
- Configuration/protocol: fixes descriptor and receive-info layouts, `MAX_RECV_BUFS`, `MAX_PACKET_BUDGET`, and the callback contract for direct packet delivery versus NAPI events.
- Dependencies: depends on shared receive-header definitions from `liquidio_common.h` and on `struct octeon_device`.
- Integration role: defines the driver-facing RX queue ABI used by the device core, NIC stack glue, and representor/dispatch consumers.
- Risks: allocator helpers pack `octeon_recv_info` and `octeon_recv_pkt` contiguously and use `GFP_ATOMIC`; any layout drift affects interrupt-context allocation and dispatch consumers.
- Study notes: treat this as the map for `octeon_droq.c`; the key conceptual split is between raw ring state (`octeon_droq`) and dispatched packet containers (`octeon_recv_info`/`octeon_recv_pkt`).
