# Research: sources/bpf-next/scripts/selinux/mdp/Makefile

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/selinux/mdp/Makefile`
- Purpose: builds the `mdp` host utility and declares generated cleanup targets.
- Important symbols/configuration: `hostprogs-always-y += mdp`; `HOST_EXTRACFLAGS` adds kernel and SELinux include paths from `srctree`/`objtree`; `clean-files := policy.* file_contexts`.
- Dependencies/integration: this is Kbuild host-tool plumbing for `mdp.c`, which consumes generated kernel SELinux headers such as `classmap.h`.
- Risks/study notes: include path correctness is essential because `mdp.c` pulls kernel-generated policy metadata headers directly.
