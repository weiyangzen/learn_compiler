# Research: sources/binutils-gdb/gas/testsuite/gas/i386/prefetch.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/prefetch.s`
Purpose: raw `.insn` coverage for AMD and Intel prefetch opcode groups across all ModRM `/0`..`/7` forms. Important symbols/config: macro `try`, labels `amd_prefetch` and `intel_prefetch`; integration role: low-level encoding/disassembly sweep for prefetch opcodes; risks/study notes: this tests opcode-space decoding more than semantic mnemonic legality.
