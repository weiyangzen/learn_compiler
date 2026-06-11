# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-compatibility-gnu.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/attr-compatibility-gnu.s`
C6x ABI compatibility-string test. It emits `Tag_ABI_compatibility, 1, "gnu"`, giving the linker a vendor/version compatibility record to merge. Risk/study: string payloads are part of the ABI surface.
