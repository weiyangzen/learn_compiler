# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs.c`
- Purpose: core verbs integration layer for HFI1: device registration, transport opcode dispatch, send path selection (PIO vs SDMA), packet handling, pkey enforcement, tx descriptor construction, completion handling, and hardware-stat plumbing.
- Important symbols/configuration: many module params (`lkey_table_size`, `max_*`, `piothreshold`, `sge_copy_mode`, `wss_*`); opcode tables `ib_hfi1_wc_opcode`, `hdr_len_by_opcode`, `opcode_handler_tbl`, `pio_opmask`; receive dispatchers `hfi1_ib_rcv()`, `hfi1_16B_rcv()`, `hfi1_kdeth_*_rcv()`; send path `hfi1_verbs_send()`, `_send_dma()`, `_send_pio()`; registration via `hfi1_register_ib_device()`.
- Dependencies: RDMA core/rdmavt APIs, HFI1 device/port/QP infrastructure, trace hooks, SDMA and PIO machinery, sysfs/debugfs/fault hooks, and management helpers.
- Integration role: this is the top-level verbs bridge between the HFI1 driver and rdma-core/rdmavt; most other files here plug into tables or callbacks registered from this file.
- Risks/study notes: behavior is heavily table-driven, so opcode/length/handler mismatches are high-impact. `egress_pkey_check()` is enforced once per user-SDMA request but per-packet for kernel verbs, which is intentional and worth remembering when comparing paths. The global counter-description caches (`dev_cntr_descs`, `port_cntr_descs`) are shared process-wide and tied to register/unregister lifetime.
