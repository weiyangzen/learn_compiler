# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/startstop.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/startstop.s`
Weakly references `__start_xx/__stop_xx`, then loads their GOT pcrel addresses; defines three unique `xx` sections with bytes. Purpose is start/stop symbol synthesis for unique sections.
