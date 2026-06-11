# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.c

Source group: `group-002411-2aa8a6ad47b0`
Grouped report: `Docs/researches/groups/group-002411-2aa8a6ad47b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.c`

- Purpose: PF-side SR-IOV control plane for `bnx2x`. It owns VF lifecycle (`acquire/init/setup/teardown/close/release`), VF resource bookkeeping, FLR cleanup, PF<->VF bulletin handling, VF ndo-facing policy (`set_vf_mac/vlan/link/spoofchk`), and SR-IOV enable/disable sequencing.
- Important symbols/configuration: `bnx2x_vf_op_prep()` is the common guard for PF-open/SR-IOV-enabled/VF-valid access; `bnx2x_iov_init_one()` allocates `vfdb` and reads PCI/IGU topology; `bnx2x_enable_sriov()` rewrites IGU CAM entries and calls `pci_enable_sriov()`; `bnx2x_vf_acquire()/bnx2x_vf_init()` transition VFs through `VF_FREE -> VF_ACQUIRED -> VF_ENABLED`; `bnx2x_vf_queue_setup()/teardown()` wrap queue ramrods; `bnx2x_vf_handle_flr_event()` and `bnx2x_vf_flr_clnup()` implement reset cleanup; `bnx2x_crc_vf_bulletin()/bnx2x_sample_bulletin()` protect bulletin coherency with CRC.
- Dependencies: heavy use of queue/object APIs from `bnx2x_sp` and `bnx2x_cmn`, PCI SR-IOV capability reads, DMA-backed bulletin/mailbox memory, firmware “storm” memories via `REG_WR*`, IGU/PGLUE/PBF/DORQ registers, and statistics coordination through `bnx2x_stats_safe_exec()`.
- Integration role: this is the PF orchestration layer that connects Linux ndo operations and async device events to firmware-visible VF state. `bnx2x_iov_task()` drains deferred FLR and mailbox work from `bnx2x_iov_wq`; stats code calls back into `bnx2x_iov_adjust_stats_req()`; VF mailbox code relies on the data structures initialized here.
- Risks: many flows rely on exact PF/VF state and queue logical state checks, so stale state can mis-sequence ramrods; FLR cleanup acks all requested VFs to avoid MCP interrupt loops, which is safe but broad; queue/CID decoding assumes VF CID layout and max VF count; several operations rely on `pretend` context switches before register writes; `bnx2x_set_vf_vlan()` appears to log “updated” only when `rc` is nonzero, which is suspicious.
- Study notes: track three parallel state machines when reading: VF lifecycle (`VF_*`), per-queue logical state, and bulletin validity bits. The most useful path to study first is `bnx2x_iov_init_one() -> bnx2x_enable_sriov() -> bnx2x_vf_acquire() -> bnx2x_vf_init() -> bnx2x_vf_queue_setup()`.
