# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.h`
- Purpose: data-model header for PF microcode and engine-group management.
- Important symbols: ucode metadata structs, engine availability/reservation structs, mirroring metadata, `struct otx_cpt_eng_grps`, and exported management APIs.
- Dependencies: PCI/module headers plus low-level HW types.
- Integration role: defines persistent PF-side state for microcode images, engine allocation, sysfs attributes, and per-group bookkeeping.
- Risks: `OTX_CPT_MAX_ETYPES_PER_GRP` is set to `1`, so much of the implementation is effectively constrained to single-engine-type groups even though some code is written more generically.
- Study notes: `eng_ref_cnt[]` is the shared refcount array that protects physical engines from being disabled while reused.
