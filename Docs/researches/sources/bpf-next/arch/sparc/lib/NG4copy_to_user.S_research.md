# Research: sources/bpf-next/arch/sparc/lib/NG4copy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4copy_to_user.S`
Store-side wrapper over `NG4memcpy.S`, configuring user ASI stores and `STORE_ASI=ASI_BLK_INIT_QUAD_LDD_AIUS` plus the standard exception-table and `%asi`-checking preamble. It exists purely to parameterize the shared NG4 memcpy engine for raw user copies. Main study note: compare with `M7copy_to_user.S` for similar wrapper strategy but fewer knobs.
