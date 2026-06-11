# Research: sources/bpftrace/src/arch/arch.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/arch.h`
Purpose: architecture abstraction contract. Important symbols: `Machine` enum, `Arch<M>` template API for assembly arch name, pointer width, C defs, register translation, calling convention, stack offsets, return/PC/SP registers, watchpoint modes; `current()` maps compile-time macros to `Machine`; `using Host = Arch<current()>`. Dependencies/integration: key ABI layer for probe argument/register decoding and Clang target definitions. Risks/study notes: offsets are hardcoded against kernel `pt_regs` layouts; comment already flags this as transitional until BTF-based field access replaces static offsets.
