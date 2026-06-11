# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hw_v2.c

Source group: `group-001988-0f1757a615d0`
Grouped report: `Docs/researches/groups/group-001988-0f1757a615d0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hw_v2.c`

- Purpose: main HIP08/HIP09+ HNS RoCE v2/v3 implementation file. It binds the Linux RDMA verbs layer to HNS hardware for queue pair lifecycle, send/recv posting, CQ/EQ processing, SRQ support, memory region programming, mailbox/CMQ command transport, hardware capability discovery, reset handling, and HNAE3 client registration.
- Important symbols and flows:
  - WQE construction: `set_data_seg_v2`, `set_frmr_seg`, `set_atomic_seg`, `set_rc_inl`, `set_rwqe_data_seg`, `set_ud_wqe`, `set_rc_wqe`. These translate `ib_send_wr` into hardware RC/UD WQEs, including inline data, extended SGE chains, atomics, and fast-reg MR.
  - Posting paths: `hns_roce_v2_post_send`, `hns_roce_v2_post_recv`, `hns_roce_v2_post_srq_recv`. They handle queue overflow checks, owner-bit setting, tracing, doorbell writes, and direct-WQE optimization.
  - CQ/WC path: `hns_roce_v2_poll_cq`, `hns_roce_v2_poll_one`, `fill_send_wc`, `fill_recv_wc`, `get_cqe_status`, `hns_roce_v2_req_notify_cq`, `hns_roce_v2_cq_clean`. These decode CQEs into `ib_wc`, update consumers, and fall back to software flushing during reset/uninit.
  - QP state machine: `hns_roce_v2_modify_qp` plus helpers `modify_qp_reset_to_init`, `modify_qp_init_to_rtr`, `modify_qp_rtr_to_rts`, `hns_roce_v2_set_path`, `fill_cong_field`. These program QPC context/masks and handle path, access flags, congestion mode, loopback, PSNs, RNR/retry/timeout, and SRQ/XRC-specific bits.
  - Capability/profile setup: `hns_roce_v2_profile`, `hns_roce_v2_pf_profile`, `hns_roce_v2_vf_profile`, `hns_roce_query_caps`, `load_func_res_caps`, `apply_func_caps`, `set_hem_page_size`, `hns_roce_v2_set_bt`. This is the hardware bring-up path for PF/VF resource partitioning and page-table geometry.
  - Command transport: `hns_roce_cmq_send`, `__hns_roce_cmq_send`, `hns_roce_cmq_setup_basic_desc`, `v2_post_mbox`, `v2_wait_mbox_complete`, `v2_poll_mbox_done`. CMQ is the synchronous admin queue; mailbox commands are layered on top.
  - Reset/error paths: `check_aedev_reset_status`, `v2_chk_mbox_is_avail`, `hns_roce_function_clear`, `hns_roce_hw_v2_reset_notify_*`, `hns_roce_v2_dereg_mr`. The driver aggressively disables doorbells/commands during reset and tries to preserve rollback semantics with HNAE3.
  - Event/interrupt path: `hns_roce_v2_init_eq_table`, `hns_roce_v2_create_eq`, `hns_roce_v2_aeq_int`, `hns_roce_v2_ceq_int`, `hns_roce_ceq_work`, `hns_roce_v2_msix_interrupt_*`. AEQs carry async/device events; CEQs schedule CQ completion handling.
  - Device registration: `hns_roce_hw_v2_get_cfg`, `hns_roce_hw_v2_init_instance`, `hns_roce_hw_v2_uninit_instance`, `hns_roce_hw_v2_client`, module init/exit. This is the HNAE3 client glue.
- Dependencies:
  - Linux RDMA core APIs: `ib_qp`, `ib_cq`, `ib_srq`, `ib_wc`, `ib_modify_qp`, `rdma_ah_*`, `rdma_read_gid_l2_fields`, `rdma_user_mmap_disassociate`.
  - Internal HNS layers: `hns_roce_common/device/cmd/hem/bond`, hardware macros from `hns_roce_hw_v2.h`, CMQ/mailbox helpers, table allocators, tracing hooks.
  - NIC/HNAE3 integration: `struct hnae3_handle`, `ae_algo->ops`, reset state, IRQ vectors, netdev, DSCP/priority lookup.
- Integration role:
  - Acts as the hardware-specific backend behind `struct hns_roce_hw` and `struct ib_device_ops`.
  - Bridges three layers: RDMA verbs API, HNS internal resource managers/tables, and HNAE3/NIC reset and interrupt services.
  - Encodes ABI-relevant hardware layout indirectly through QPC/CQC/MPT/SRQC programming and WQE/CQE formats shared with firmware/hardware.
- Risks and tricky areas:
  - Hardware revision split is pervasive (`PCI_REVISION_ID_HIP08` vs `HIP09`), affecting QPC size, GMV vs SGID handling, free-MR workaround, VLAN behavior, and capability interpretation.
  - Queue ownership and ordering depend on barriers (`dma_wmb`, `dma_rmb`, `rmb`) and producer/consumer math; regressions here would be silent and severe.
  - Reset handling intentionally converts some command failures into benign outcomes when mailboxes become unavailable; debugging real faults may be difficult.
  - DIP-based congestion context (`dip_xa`) is reference-counted and shared by DGID; leaks or mismatched decrement on destroy would skew congestion behavior.
  - Free-MR path for HIP08 uses reserved loopback QPs/CQ/PD as a firmware workaround; it is specialized and easy to break if unrelated MR teardown code changes.
  - CQ error handling flushes QPs except for `GENERAL_ERR`; behavior depends on vendor-defined status semantics.
- Study notes:
  - Read top-down in subsystems: posting, polling, CMQ/mailbox, profile/init, QP modify/query, EQ/IRQ, reset glue.
  - The most hardware-sensitive code is the context fill logic and the owner/doorbell ordering rules.
  - `hns_roce_hw_v2` near the end is the best index of what services this file provides to the rest of the driver.
