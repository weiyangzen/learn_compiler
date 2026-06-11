# Research: sources/bpf-next/arch/sparc/lib/NG4copy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4copy_from_user.S`
Minimal wrapper that instantiates `NG4memcpy.S` as `NG4copy_from_user`, using user-ASI loads plus integer/FP exception-table labels and `EX_RETVAL(0)`. The `PREAMBLE` matches the standard user-copy pattern by checking `%asi` and falling back to `raw_copy_in_user`. Integration and risks are those of `NG4memcpy.S`.
