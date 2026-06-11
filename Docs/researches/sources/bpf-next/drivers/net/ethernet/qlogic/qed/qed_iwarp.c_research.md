# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iwarp.c

Source group: `group-002618-ce53437fafb0`
Grouped report: `Docs/researches/groups/group-002618-ce53437fafb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iwarp.c`
- Purpose: main iWARP transport/control implementation for QED RDMA. It initializes device limits, allocates/offloads QPs and TCP endpoints, drives MPA negotiation, manages passive listeners, and handles LL2-based SYN/MPA packet processing plus firmware async events.
- Important symbols/configuration:
  - Defaults and limits: `QED_IWARP_ORD_DEFAULT`, `QED_IWARP_IRD_DEFAULT`, `QED_IWARP_MAX_FW_MSS`, receive-window defaults per chip/port count, keepalive/retry defaults.
  - Core object lifecycles: `qed_iwarp_create_qp()`, `qed_iwarp_modify_qp()`, `qed_iwarp_destroy_qp()`, `qed_iwarp_create_ep()`, `qed_iwarp_destroy_ep()`.
  - Connection flow: `qed_iwarp_connect()`, `qed_iwarp_accept()`, `qed_iwarp_reject()`, `qed_iwarp_mpa_received()`, `qed_iwarp_mpa_offload()`, `qed_iwarp_mpa_complete()`.
  - LL2 packet path: `qed_iwarp_ll2_start()`, `qed_iwarp_ll2_comp_syn_pkt()`, `qed_iwarp_ll2_comp_mpa_pkt()`, FPDU helpers such as `qed_iwarp_mpa_classify()`, `qed_iwarp_send_fpdu()`, `qed_iwarp_recycle_pkt()`.
  - Async dispatch: `qed_iwarp_async_event()` maps firmware event codes to endpoint/QP state transitions and upper-layer callbacks.
- Dependencies:
  - Uses QED context/SPQ/LL2/OOO infrastructure via `qed_cxt_*`, `qed_sp_*`, `qed_ll2_*`, `qed_ooo_*`, and hardware register helpers.
  - Depends heavily on firmware ramrod layouts and event formats (`iwarp_*_ramrod_data`, `event_ring_data`, `unaligned_opaque_data`).
  - Uses Linux networking headers to parse Ethernet/VLAN/IP/TCP SYN traffic for passive open.
- Integration role:
  - Bridges the RDMA-facing `qed_rdma_qp`/CM APIs to firmware offload commands.
  - Uses LL2 loopback/drop queues to realign fragmented or unaligned MPA FPDUs before handing them to firmware.
  - Registers protocol async callbacks in `qed_iwarp_setup()` and programs parser search in `qed_iwarp_init_hw()`.
- Risks:
  - Fixed-size private-data buffers (`QED_MAX_PRIV_DATA_LEN` backing `in_pdata/out_pdata`) are written with `memcpy()` in connect/accept/reject paths without visible bounds checks here.
  - Multiple teardown races are managed by spinlocks and state variables; correctness depends on strict pairing of `qp_lock`, `iw_lock`, `READ_ONCE`, and `smp_store_release`.
  - CID cleanup/wait logic relies on firmware async cleanup unless recovery is in progress; stalled events can block shutdown.
  - MPA/FPDU alignment code is intricate and sensitive to length/offset correctness; errors can leak/recycle the wrong LL2 buffer or leave stale partial state.
- Study notes:
  - Read this as four subsystems: QP/CID management, endpoint/CM state machine, LL2 SYN/MPA receive path, async firmware event handling.
  - The passive path preallocates endpoints/CIDs to avoid memory allocation during SYN processing.
  - `ep->cid` migrates from TCP CID to QP CID after successful MPA offload; that transition is central to later async handling.
