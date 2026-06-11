# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.h`
- Purpose: small header for OcteonTX2 CPT devlink wrapper state and registration APIs.
- Important symbols: `struct otx2_cpt_devlink`, `otx2_cpt_register_dl()`, `otx2_cpt_unregister_dl()`.
- Dependencies: common PF/common headers and devlink type.
- Integration role: connects PF driver state to devlink lifetime management.
- Risks: minimal by itself; mainly a glue header around ownership of `struct devlink *`.
