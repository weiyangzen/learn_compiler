# Research: sources/bpf-next/arch/hexagon/Kconfig

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/Kconfig`
Defines the Hexagon architecture’s main Kconfig surface: selects generic kernel features, enables MMU/SMP/perf/stacktrace/frame pointers, defines machine choice (`HEXAGON_COMET`), arch version, default cmdline, and CPU count. This is the main configuration contract for the arch; study note is that many capabilities are enabled by generic selects rather than arch-private code in this subset.
