# Research: sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx-plt.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx-plt.s`
Purpose: PLT-like `blx bar` erratum fixture. Risk: because `blx` changes state, linker must juggle both erratum workarounds and interworking semantics.
