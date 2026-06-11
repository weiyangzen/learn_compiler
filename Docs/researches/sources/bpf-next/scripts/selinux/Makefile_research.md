# Research: sources/bpf-next/scripts/selinux/Makefile

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/selinux/Makefile`
- Purpose: minimal build glue for SELinux helper scripts.
- Important symbols/configuration: `subdir-y := mdp` causes the `mdp` subdirectory to participate in the host-tools build.
- Dependencies/integration: depends on Kbuild’s `subdir-y` handling; it delegates actual compilation to `scripts/selinux/mdp/Makefile`.
- Risks/study notes: no local safeguards or conditionals; any issues are pushed into the subdir.
