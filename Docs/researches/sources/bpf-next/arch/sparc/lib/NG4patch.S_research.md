# Research: sources/bpf-next/arch/sparc/lib/NG4patch.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4patch.S`
Runtime patcher for Niagara-4 copy ops, bzero/memset, page ops, and `fls`/`__fls`. Notable integration detail is that `niagara4_patch_bzero` points `__clear_user` and `tsb_init` at `NGclear_user`/`NGtsb_init`, so even the NG4 family reuses older Niagara symbols for some helpers. Risks are cross-family symbol coupling and handwritten instruction patching.
