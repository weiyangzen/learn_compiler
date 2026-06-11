# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf.h`
Purpose: PF-side object model. It defines the PF device container, per-VF bookkeeping, FLR work items, and public PF mailbox/inline-LF helper prototypes.

Important symbols/configuration: `struct otx2_cptpf_dev`, `struct otx2_cptvf_info`, `struct cptpf_flr_work`, AF/PF and VF/PF mailbox instances, engine-group state, inline LF state for CPT0/CPT1, and devlink handle.

Dependencies: common CPT types, microcode/group manager header, and LF header.

Integration role: this is the top-level PF state carried through probe/remove, SR-IOV enable/disable, mailbox workqueues, engine-group programming, and inline-IPsec setup.

Risks: one struct owns many independently initialized subsystems; cleanup ordering is important; dual-block support (`lfs` plus `cpt1_lfs`) adds state branching throughout PF code.

Study notes: use this as the map when reading `otx2_cptpf_main.c`, `otx2_cptpf_mbox.c`, and `otx2_cptpf_ucode.c`.
