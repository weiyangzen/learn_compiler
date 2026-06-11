# Research: sources/binutils-gdb/ld/testsuite/ld-size/size64-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size64-1.s`
64-bit analogue of `size32-1.s`, using `.quad` instead of `.long`. It checks size relocations, addends, and undefined-symbol handling for 64-bit shared-object data. Integration is the same, but with 64-bit relocation classes. Risk/study: watch for sign/zero extension differences when comparing with 32-bit outputs.
