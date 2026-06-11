# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.h`
Purpose: shared types and prototypes for microcode and engine-group management.

Important symbols/configuration: engine-group limits (`OTX2_CPT_MAX_ETYPES_PER_GRP`, `OTX2_CPT_MAX_ENGINES`, `OTX2_CPT_UCODE_SZ`), microcode type enums, firmware header structs, `struct otx2_cpt_ucode`, engine availability/reservation structs, mirroring metadata, `struct otx2_cpt_eng_grp_info`, and `struct otx2_cpt_eng_grps`.

Dependencies: PCI/types/module headers plus hardware/common CPT headers. Used primarily by PF main and PF mailbox code.

Integration role: this header defines the persistent model that `otx2_cptpf_ucode.c` manipulates and that PF code consults when answering VF queries or binding LFs to engine groups.

Risks: the `eng_ref_cnt` and per-group `bmap` arrays are core correctness structures; bugs in count/mask bookkeeping would misprogram shared hardware state across all consumers.

Study notes: map each struct field to the manager code: `avail` for free-count accounting, `engs[].bmap` for actual core assignment, `mirror` for ucode sharing, and `rid` for firmware directory/version selection.
