# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_mbox.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_mbox.c`
- Purpose: PF-side VF mailbox protocol handling and per-VF queue/group configuration.
- Important symbols/config: `cpt_send_msg_to_vf`, `cpt_mbox_send_ack`, `cpt_cfg_qlen_for_vf`, `cpt_cfg_vq_priority`, `cpt_bind_vq_to_grp`, `cpt_handle_mbox_intr`, and exported `cpt_mbox_intr_handler`.
- Dependencies/integration/risk: tightly coupled to PF queue register format (`cptx_pf_qx_ctl`) and `struct cpt_vf_info`. The protocol is simple and synchronous; invalid VF requests mostly log and continue, so PF robustness depends on VFs behaving correctly.
