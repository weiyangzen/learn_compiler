# Research: sources/bpf-next/drivers/nfc/st-nci/ndlc.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/ndlc.c`
Purpose: Implements ST’s NDLC low-level reliable link layer: PCB framing, ACK/NACK/WAIT handling, retransmission queues, and watchdog timers.

Important symbols/configuration: timers `T1`, `T1_WAIT`, `T2`; PCB bit definitions; queues `send_q`, `ack_pending_q`, `rcv_q`; work-driven state machine `llt_ndlc_sm_work`.

Dependencies/integration: sits between bus PHYs and the NCI core. `ndlc_send` prepends PCB, PHY `write` transmits raw frames, and received data frames are forwarded to `nci_recv_frame`.

Risks/study notes: retransmission logic rewrites PCB bits in queued SKBs. `T2` expiry closes the link and sets `hard_fault = -EREMOTEIO`. Cleanup purges `rcv_q` and `send_q` but not `ack_pending_q`, which merits attention when studying teardown behavior.
