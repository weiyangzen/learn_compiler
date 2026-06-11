# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_mbox.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_mbox.c`
- Purpose: PF-side mailbox handler for VF configuration requests.
- Important symbols: `otx_cpt_mbox_intr_handler`, `otx_cpt_handle_mbox_intr`, `otx_cpt_cfg_qlen_for_vf`, `otx_cpt_bind_vq_to_grp`.
- Dependencies: mailbox opcode definitions, PF queue-control register union from `otx_cpt_hw_types.h`, and engine-group/microcode capability helpers.
- Integration role: translates VF requests into PF MMIO updates and engine-group bindings, then replies with ACK/NACK or data-bearing responses.
- Risks: VF-originated `QLEN`, priority, and group IDs are written directly into PF queue config after light validation; binding outcome depends on current engine-group microcode type.
- Study notes: `QBIND_GRP` is the key handshake that returns whether the VF is attached to SE or AE engines.
