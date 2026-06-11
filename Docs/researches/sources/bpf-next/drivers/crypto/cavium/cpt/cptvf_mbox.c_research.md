# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_mbox.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_mbox.c`
- Purpose: VF-side mailbox client for PF coordination.
- Important symbols/config: `cptvf_send_msg_to_pf`, `cptvf_handle_mbox_intr`, `cptvf_send_msg_to_pf_timeout`, and the exported helpers `cptvf_check_pf_ready`, `cptvf_send_vq_size_msg`, `cptvf_send_vf_to_grp_msg`, `cptvf_send_vf_priority_msg`, `cptvf_send_vf_up/down`.
- Dependencies/integration/risk: relies on PF interrupts being enabled and processed quickly; state is tracked with simple `pf_acked/pf_nacked` booleans plus polling sleeps. There is no locking around mailbox state, so the protocol assumes serialized mailbox use.
