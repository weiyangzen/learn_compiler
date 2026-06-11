# Research: sources/bpf-next/arch/sparc/lib/NGcopy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGcopy_to_user.S`
Store-side Niagara wrapper over `NGmemcpy.S`. It swaps in user ASI stores, `STORE_ASI=ASI_BLK_INIT_QUAD_LDD_AIUS`, `EX_RETVAL(%g0)`, and the normal `%asi` validation preamble before fallback to `raw_copy_in_user`. Risks are inherited from `NGmemcpy.S`, especially ASI restoration on faults.
