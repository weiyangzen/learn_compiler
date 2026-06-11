# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_mbox.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_mbox.c`
- Purpose: VF-side mailbox transport and synchronous wait-for-ACK helpers.
- Important symbols: `otx_cptvf_handle_mbox_intr`, `cptvf_send_msg_to_pf_timeout`, and exported send helpers for READY/QLEN/QBIND/VQ_PRIORITY/VF_UP/VF_DOWN.
- Dependencies: VF device state and common mailbox definitions.
- Integration role: encapsulates PF handshake during probe and runtime reconfiguration.
- Risks: timeout/poll model uses `msleep(10)` loops up to 2 seconds and shared boolean flags `pf_acked`/`pf_nacked`; no generation counter means correctness assumes strictly serialized mailbox use.
- Study notes: PF responses sometimes carry data in `mbx.data` rather than pure ACK/NACK, especially READY and QBIND_GRP.
