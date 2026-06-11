# Research: sources/bpf-next/arch/arm/lib/bitops.h

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/bitops.h`
Macro template file generating atomic/non-atomic bit operation assembly for multiple source files. For ARMv6+ it uses `ldrex/strex` loops and optional SMP barriers (`testop` vs `sync_testop`), with `pldw` prefetch under ARMv7 SMP; for older cores it falls back to IRQ-disable critical sections. Integration role is code generation shared by `_set_bit`, `_clear_bit`, `_change_bit`, and test-and-* variants; the alignment “assert” is a deliberate faulting `strbne` on misaligned word pointers.
