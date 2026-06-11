# Research: sources/bpf-next/arch/sparc/lib/NGpatch.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGpatch.S`
Simple runtime patcher for Niagara copy routines. It redirects `memcpy` and raw user-copy entry points to `NGmemcpy`/`NGcopy_*` via branch rewriting. Risk and integration are identical to other `*patch.S` files.
