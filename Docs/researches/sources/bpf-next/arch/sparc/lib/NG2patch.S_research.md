# Research: sources/bpf-next/arch/sparc/lib/NG2patch.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG2patch.S`
Runtime patcher for Niagara-2 copy operations. It rewrites `memcpy`, `raw_copy_from_user`, and `raw_copy_to_user` to branch to `NG2memcpy`, `NG2copy_from_user`, and `NG2copy_to_user` respectively, using the shared handwritten branch-encoding macro. Integration is simple; risk is entirely in self-patching correctness.
