# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_common.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_common.h`
- Purpose: tiny shared header for PF/VF common enums and mailbox message format.
- Important symbols: PF/VF type enums, mailbox opcode enum `otx_cpt_mbox_opcode`, `struct otx_cpt_mbox`.
- Dependencies: Linux basic types/device headers only.
- Integration role: defines the PF<->VF control-plane protocol used by `*_mbox.c`.
- Risks: mailbox `msg`/`data` fields are raw `u64`; correctness depends on both sides interpreting opcode/data pairing identically.
