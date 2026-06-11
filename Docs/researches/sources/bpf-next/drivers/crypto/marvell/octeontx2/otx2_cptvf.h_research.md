# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf.h`
Purpose: VF-side top-level state and mailbox API declarations.

Important symbols/configuration: `struct otx2_cptvf_dev` with MMIO base, mailbox base, attached LFs, bounce buffer base, capability flags, and `eng_caps[]`; public mailbox handlers and request helpers; `blkaddr` storage for current CPT block.

Dependencies: mailbox header and LF header, which in turn pull in request-manager/common types.

Integration role: this is the VF counterpart to `otx2_cptpf.h`. Probe/remove, mailbox handling, LF initialization, and algorithm registration all route through this struct.

Risks: `eng_caps` is raw capability data copied from PF responses and later interpreted for behavior changes like SGv2 selection; incorrect initialization order would affect all subsequent datapath setup.

Study notes: use this as the anchor while reading `otx2_cptvf_main.c`, `otx2_cptvf_mbox.c`, `otx2_cptvf_reqmgr.c`, and `otx2_cptvf_algs.c`.
