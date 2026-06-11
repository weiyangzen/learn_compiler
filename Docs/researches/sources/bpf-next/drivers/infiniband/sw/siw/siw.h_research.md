# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw.h

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw.h`
- Purpose: central public/private header for the SoftiWARP (`siw`) driver. It defines device/resource limits, core object layouts, queue/RDMA state machines, helper macros, CRC helpers, and cross-file function declarations.
- Important symbols/configuration: `SIW_MAX_*` limits bound QPs/CQs/MRs/SRQs; `siw_device`, `siw_qp`, `siw_cq`, `siw_srq`, `siw_mem`, `siw_mr`, `siw_rx_stream`, `siw_iwarp_tx` are the core runtime objects; `enum siw_qp_state`, `siw_qp_attr_mask`, `siw_access_state`, `siw_wr_state` drive transitions and completion/error handling.
- Dependencies/integration: pulls in RDMA core (`ib_verbs.h`, `restrack.h`), socket/SKB/CRC kernel APIs, user ABI (`rdma/siw-abi.h`), and iWARP protocol definitions from local `iwarp.h`. Most `.c` files in this subset include it.
- Risks: many hot-path fields are shared across socket callbacks, workqueues, and TX threads; correctness depends on lock/refcount discipline (`kref`, `rw_semaphore`, spinlocks, RCU, `READ_ONCE`/`WRITE_ONCE`). Queue helpers assume power-of-two sizes and valid producer/consumer protocols.
- Study notes: start here to map object ownership and lifetime. The inline helpers show the expected queue model, CRC model, and xarray-based object lookup pattern used throughout the driver.
