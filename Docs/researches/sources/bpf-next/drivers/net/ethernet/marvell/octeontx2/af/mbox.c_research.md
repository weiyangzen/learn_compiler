# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.c

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.c`
- Purpose: mailbox transport implementation for AF/PF/VF communication, with a CN20K-specific setup path for trigger registers.
- Important symbols/config: `msgs_offset`, `cn20k_mbox_setup()`, `otx2_mbox_setup()`, `otx2_mbox_init()`, `otx2_mbox_regions_init()`, `otx2_mbox_msg_send_data()`, `otx2_mbox_wait_for_rsp()`, `otx2_mbox_alloc_msg_rsp()`, `otx2_mbox_get_rsp()`, and `otx2_mbox_check_rsp_msgs()`.
- Dependencies: `mbox.h` provides layout and message types; `cn20k/reg.h` supplies CN20K trigger offsets; `is_cn20k()` gates the setup variant; tracepoints instrument send/wait/check paths.
- Integration role: everything above AF hardware programming depends on this shared control-plane transport. CN20K support here is mostly trigger/register selection; the message buffer format stays common.
- Risks: response handling is polling-based with fixed timeouts. Correctness depends on ordering around shared memory writes (`smp_wmb()` before trigger). Bounce-buffer mode copies only payload/body into hardware mailboxes before signaling, so header accounting must stay consistent.
- Study notes: understand the two orthogonal axes: direction (`AFPF`, `PFAF`, `PFVF`, `VFPF`) and channel (`DOWN` vs `UP`). CN20K differs mainly in trigger CSR encoding and shift widths.
