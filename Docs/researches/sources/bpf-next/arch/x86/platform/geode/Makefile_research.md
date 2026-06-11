# Research: sources/bpf-next/arch/x86/platform/geode/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/geode/Makefile`
Build manifest for Geode platform support, wiring `CONFIG_GEODE_COMMON`, `CONFIG_ALIX`, `CONFIG_NET5501`, and `CONFIG_GEOS` to their board/helper objects. Integration role is purely Kbuild selection; study this first to see which board files share `geode-common.o`.
