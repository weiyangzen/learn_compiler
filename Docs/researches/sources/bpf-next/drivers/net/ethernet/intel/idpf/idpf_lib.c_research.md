# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lib.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lib.c`
- Purpose: core runtime library for adapter/vport lifecycle, vector allocation, mailbox interrupt setup, netdev creation, MAC/promisc state, reset orchestration, soft-reset queue reconfiguration, DMA helpers, and netdev ops wiring.
- Important symbols: `idpf_intr_req`/`idpf_intr_rel` manage MSI-X and LAN/RDMA vector partitioning; `idpf_cfg_netdev` derives features from capability bits and installs `idpf_netdev_ops`; `idpf_vport_open`/`idpf_vport_stop` perform queue/vector bringup/teardown; `idpf_init_task`, `idpf_service_task`, `idpf_mbx_task`, and `idpf_vc_event_task` drive async init/reset/mailbox servicing; `idpf_initiate_soft_reset` clones vport state to reallocate queues without tearing down everything first.
- Dependencies/integration: central coordinator across `virtchnl` messaging, `idpf_main` probe/remove, XDP/XSK, PTP, IDC, mailbox register ops, and per-vport `user_config`. Uses multiple locks (`vport_ctrl_lock`, `vector_lock`, spinlocks on filter lists) plus delayed workqueues.
- Risks/study notes: promiscuous-mode tracking looks inconsistent because one path sets `__IDPF_PROMISC_MC` on `adapter->flags` while others use `config_data->user_flags`; `idpf_change_mtu` writes `netdev->mtu` before the soft reset and does not visibly roll it back on failure; `idpf_addr_unsync` ignores delete errors; vector allocation logic has several coupled pools/default-vport rules worth tracing alongside `IDPF_MIN_Q_VEC` and reserved-vector constants.
