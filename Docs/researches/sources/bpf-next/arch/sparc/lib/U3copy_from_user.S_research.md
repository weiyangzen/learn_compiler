# Research: sources/bpf-next/arch/sparc/lib/U3copy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U3copy_from_user.S`
Wrapper that instantiates `U3memcpy.S` as `U3copy_from_user` with user-ASI loads and `EX_RETVAL(0)`. Visible asymmetry: unlike many other user-copy wrappers in this manifest, this file does not define a local `PREAMBLE`, so all pre-copy `%asi` handling is whatever `U3memcpy.S` itself provides when included. Study note: that difference is worth checking against callers if researching user ASI setup paths.
