# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_vf.c

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_vf.c`
- VF-side SR-IOV control plane implementation for `qed`: it allocates mailbox/bulletin DMA buffers, negotiates resources with the PF, sends TLV-encoded control requests, and translates PF replies into queue/vport/tunnel/filter/coalesce state used by upper layers.
- The core mailbox flow is `qed_vf_pf_prep()` -> `qed_send_msg2pf()` -> `qed_vf_pf_req_end()`. It serializes access with `vf_iov_info->mutex`, writes a DMA address into the USTORM VF zone, uses `wmb()/dma_rmb()` around the trigger/poll path, and polls PF completion with a short `udelay()` phase followed by `msleep()`.
- `qed_vf_pf_acquire()` is the most important setup handshake. It advertises VF FW/HSI versions and capabilities, retries on channel timeout, reduces requested resources on `PFVF_STATUS_NO_RESOURCE`, handles old-PF compatibility via `VFPF_ACQUIRE_CAP_PRE_FP_HSI`, and updates `qed_dev` hardware identity plus bulletin sizing from the PF response.
- `qed_vf_hw_prepare()` wires BAR/FID state, allocates coherent request/reply/bulletin buffers, decides whether the VF can use the mapped doorbell BAR, and contains a notable fallback: if a multi-hwfn/100G VF acquires successfully but the PF does not report doorbell BAR size, it releases and re-acquires without mapped-doorbell mode.
- Queue/vport/tunnel/coalesce/filter helpers all follow the same TLV pattern. Notable helpers are `qed_vf_pf_add_qid()` for modern queue-qid aware PFs, `qed_vf_pf_rxq_start()`/`txq_start()` for producer/doorbell discovery, `qed_vf_pf_vport_update()` for composite per-feature TLV lists, and `qed_vf_pf_tunnel_param_update()` for tunnel mode/class/UDP-port negotiation.
- Bulletin handling is split between `qed_vf_read_bulletin()` and `qed_iov_vf_task()`. The VF snapshots the bulletin, validates it with CRC32 and versioning, updates a shadow copy, and then drives MAC forcing, UDP tunnel port refresh, and link refresh through protocol callbacks plus `qed_link_update()`.
- Risks and study notes: this file is highly ABI-sensitive to PF expectations in `qed_vf.h`; legacy-vs-modern PF branches materially change queue producer/doorbell calculation; timeout/retry values are fixed constants; and `qed_vf_handle_vp_update_tlvs_resp()` appears to treat any nonzero TLV status as “succeeded”, which is suspicious because failure codes are also nonzero.
