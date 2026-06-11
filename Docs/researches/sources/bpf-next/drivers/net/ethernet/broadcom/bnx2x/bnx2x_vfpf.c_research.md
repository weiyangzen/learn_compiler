# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_vfpf.c

Source group: `group-002411-2aa8a6ad47b0`
Grouped report: `Docs/researches/groups/group-002411-2aa8a6ad47b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_vfpf.c`

- Purpose: VF/PF mailbox implementation on both sides of the channel. It builds outgoing VF TLVs, sends them through the shared mailbox doorbell path, copies PF responses with DMAE, and on the PF side dispatches incoming VF requests into the SR-IOV operations in `bnx2x_sriov.c`.
- Important symbols/configuration: `bnx2x_vfpf_prep()/finalize()` serialize mailbox access with `vf2pf_mutex`; `bnx2x_send_msg2pf()` programs the VF->PF channel and waits for completion; VF client APIs include `bnx2x_vfpf_acquire/init/setup_q/config_mac/config_rss/update_vlan/storm_rx_mode/release`; PF dispatch path is `bnx2x_vf_mbx_schedule() -> bnx2x_vf_mbx() -> bnx2x_vf_mbx_request()`.
- Dependencies: depends on SR-IOV state/types from `bnx2x_sriov.h`, CRC support for bulletin finalization, DMAE copy helpers for PF<->VF memory transfer, and firmware storm mailbox state registers (`CSTORM_VF_PF_CHANNEL_*`).
- Integration role: this file is the glue between guest VF driver behavior and PF policy enforcement. PF-side handlers translate wire TLVs into queue/object operations, validate MAC/VLAN policy against the bulletin board, and return resource/bulletin metadata in acquire responses.
- Risks: mailbox protocol correctness depends on TLV layout and response ordering; `bnx2x_vf_mbx_resp_send_msg()` deliberately writes the response body before the status header because the VF treats the header as completion-sensitive. Visible correctness hazards include an off-by-one style VF-ID boundary check in `bnx2x_vf_mbx_schedule()` (`>` instead of `>=`) and the unknown-TLV response path passing `PFVF_STATUS_NOT_SUPPORTED` into `bnx2x_vf_mbx_resp()`, which maps only `0` and `-ENOMEM` specially and otherwise returns generic failure.
- Study notes: follow both directions separately. For VF-side behavior, start at `bnx2x_vfpf_acquire()` and `bnx2x_vfpf_setup_q()`. For PF-side behavior, start at `bnx2x_vf_mbx()` and then read the per-op handlers (`_acquire`, `_init_vf`, `_setup_q`, `_set_q_filters`, `_update_rss`, `_update_tpa`). The bulletin board is part of the protocol, not just a side channel: MAC/VLAN policy and link updates are enforced through it.
