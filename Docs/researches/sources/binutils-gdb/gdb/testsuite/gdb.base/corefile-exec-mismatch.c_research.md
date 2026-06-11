# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-exec-mismatch.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-exec-mismatch.c`
Purpose: generates two build variants so a core file can be compared against a mismatched executable. Key symbols/config: `GEN_CORE` toggles presence of local `crashfunc()` and abort path. Dependencies/integration: build system must compile both modes. Risks/study notes: extremely dependent on test harness using the right binary/core pairing.
