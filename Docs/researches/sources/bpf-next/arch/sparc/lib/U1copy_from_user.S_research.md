# Research: sources/bpf-next/arch/sparc/lib/U1copy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U1copy_from_user.S`
UltraSPARC-I/II wrapper that instantiates `U1memcpy.S` as `raw_copy_from_user` using AIUS loads and block loads (`ASI_BLK_AIUS`). It defines both integer and FP exception tables, sets `EX_RETVAL(0)`, and performs the usual `%asi` check before falling back to `raw_copy_in_user`. Integration role is direct implementation of the raw symbol, not just a later patched alternative.
