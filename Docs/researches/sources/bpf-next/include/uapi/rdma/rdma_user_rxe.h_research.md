# Research: sources/bpf-next/include/uapi/rdma/rdma_user_rxe.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rdma_user_rxe.h`
RXE soft-RDMA userspace ABI exposes address-vector, work-request, SGE, DMA, queue-buffer, and mmap-info structures shared between kernel and userspace. Important symbols are `rxe_send_wr`, `rxe_send_wqe`, `rxe_recv_wqe`, `rxe_queue_buf`, and the union-heavy `rxe_av`; dependencies include socket/IP headers because addresses are stored directly. Integration role is shared-memory queue format for the RXE software provider; risks are flexible-array usage, kernel-only conditional fields inside unions, and cache-line-sensitive queue-buffer layout assumptions.
