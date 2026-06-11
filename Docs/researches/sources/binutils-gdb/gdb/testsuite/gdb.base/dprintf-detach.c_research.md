# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-detach.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf-detach.c`
Purpose: long-running loop for detach behavior with dynamic printf breakpoints. Key symbols/config: `function()` sleeps 1 second; `main` calls it 30 times. Dependencies/integration: `unistd`. Risks/study notes: repeated call site provides many detach opportunities.
