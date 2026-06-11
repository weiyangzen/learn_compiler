# Research: sources/bpf-next/arch/sparc/lib/NG2copy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG2copy_to_user.S`
Niagara-2 user-store wrapper around `NG2memcpy.S`, enabling user ASI stores, user block-store ASI, and block-init-store ASI (`ASI_BLK_INIT_QUAD_LDD_AIUS`). Important macros are `STORE`, `STORE_ASI`, `STORE_BLK`, `EX_ST`, `EX_ST_FP`, and `PREAMBLE`; integration role is the store-side specialization of the NG2 memcpy engine. Risks again center on exception/fixup correctness and the split between wrapper policy and template behavior.
