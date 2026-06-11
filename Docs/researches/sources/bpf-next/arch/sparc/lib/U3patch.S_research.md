# Research: sources/bpf-next/arch/sparc/lib/U3patch.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U3patch.S`
Runtime patcher for UltraSPARC-III (“cheetah”) copy ops. It rewrites `memcpy` and raw user-copy entry points to branch to `U3memcpy`, `U3copy_from_user`, and `U3copy_to_user`. Risk is ordinary self-patching fragility.
