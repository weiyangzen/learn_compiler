# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.h`
- Purpose: DCN2.1 HUBBUB register/mask declarations for HVM/DCHVM and VM-row watermark fields.
- Important symbols: `HUBBUB_HVM_REG_LIST`, `HUBBUB_MASK_SH_LIST_HVM`, and `HUBBUB_REG_LIST_DCN21`; public prototypes for DCHVM init and DCN21 watermark helpers.
- Dependencies: includes `dcn20_hubbub.h`.
- Integration role: exposes the extra register surface needed by the DCN21 implementation.
- Risks/study notes: the mask list makes the VM-row mirror behavior explicit, which helps explain the extra writes in the `.c` file.
