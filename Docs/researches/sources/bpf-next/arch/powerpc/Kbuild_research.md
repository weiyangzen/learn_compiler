# Research: sources/bpf-next/arch/powerpc/Kbuild

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/Kbuild`
Top-level PowerPC arch subtree inclusion list. It pulls standard subdirs (`kernel/`, `mm/`, `lib/`, `platforms/`, etc.), conditionally adds debug/virtualization/perf/kexec subtrees, and applies fatal-warning assembler/compiler flags when `CONFIG_PPC_WERROR=y`.

This is a coarse build graph root for the architecture. Study note: `subdir- += boot tools` marks cleanup-only directories, not normal `obj-y` compilation units.
