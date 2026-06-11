# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi-warn.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi-warn.s`
Purpose: negative/warning coverage for PREFETCHI with non-RIP-relative addressing. Important items: `prefetchit0/1` on `[rax+disp]` in both syntaxes. Integration role: address-form validation for ICACHE prefetch instructions. Risks/study notes: contrasts directly with the valid RIP-relative-only file.
