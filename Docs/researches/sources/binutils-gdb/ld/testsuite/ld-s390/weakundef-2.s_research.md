# Research: sources/binutils-gdb/ld/testsuite/ld-s390/weakundef-2.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/weakundef-2.s`
Purpose: PLT-focused weak-symbol test on s390. It references `d@PLT`, `wd@PLT`, and `wu@PLT`, then defines `d` and weak `wd` as functions while leaving `wu` undefined. Integration role: verifies how PLT relocation generation behaves for strong, weak-defined, and weak-undefined targets. Risk: symbol type matters here because PLT is function-oriented.
