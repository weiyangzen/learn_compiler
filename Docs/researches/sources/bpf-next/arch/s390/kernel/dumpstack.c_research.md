# Research: sources/bpf-next/arch/s390/kernel/dumpstack.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/dumpstack.c`
- Stack/register/oops reporting for s390: classifies stack pointers into task/per-CPU stacks, unwinds call traces, prints PSW/GPR state and disassembly, and drives fatal `die()` handling.
- Important symbols are `get_stack_info()`, `show_stack()`, `show_registers()`, `show_regs()`, and `die()`; dependencies include the unwind layer, lowcore stack pointers, disassembler, and debug lock reporting. Integration role is crash diagnostics, with `die_lock` serializing oops output and `debug_stop_all()` freezing the s390 debug facility.
