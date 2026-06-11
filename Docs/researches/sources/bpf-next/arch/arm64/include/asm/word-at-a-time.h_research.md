# Research: sources/bpf-next/arch/arm64/include/asm/word-at-a-time.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/word-at-a-time.h`
Purpose: arm64 word-at-a-time helpers for string scanning and safe unaligned kernel loads.

Important symbols/configuration: little-endian specialization defines `struct word_at_a_time`, `has_zero()`, `find_zero()`, `zero_bytemask()`; big-endian falls back to generic. `load_unaligned_zeropad()` uses an exception-table wrapped `ldr` under async MTE TCO disable/enable.

Dependencies/integration: used by optimized string routines and scanners; relies on extable macro support and MTE async controls.

Risks/study notes: `load_unaligned_zeropad()` intentionally tolerates page-crossing faults by zero-padding the missing tail, which is a subtle semantic contract.
