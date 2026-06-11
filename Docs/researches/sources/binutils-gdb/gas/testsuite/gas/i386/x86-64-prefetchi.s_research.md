# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-prefetchi.s`
Purpose: positive RIP-relative PREFETCHI coverage. Important items: `prefetchit0/1 0x12345678(%rip)` and Intel `BYTE PTR [rip+...]`. Integration role: acceptance and relocation handling for these instructions. Risks/study notes: very small but clarifies the allowed addressing mode.
