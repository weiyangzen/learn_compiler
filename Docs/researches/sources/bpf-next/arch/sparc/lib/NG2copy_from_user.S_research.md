# Research: sources/bpf-next/arch/sparc/lib/NG2copy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG2copy_from_user.S`
Niagara-2 user-load wrapper over `NG2memcpy.S`. It defines integer and FP exception-table macros, `LOAD(... %asi ...)`, `LOAD_BLK(... ASI_BLK_AIUS_4V ...)`, `EX_RETVAL(0)`, and the standard `%asi` `PREAMBLE` fallback to `raw_copy_in_user`. Study note: this wrapper exposes that NG2 has separate block-load ASI support beyond the plain load/store override used by generic code.
