# Research: sources/bpf-next/arch/s390/include/asm/processor.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/processor.h`
Broad CPU/thread architecture header. It defines per-CPU flag bits, `struct pcpu`, CPU-ID/timer helpers, task stack/layout constants, stack poisoning, `struct thread_struct` with FP/PER/RI/GS/pfault fields, thread-start macros, PSW load/extract helpers, machine-check mask helpers, wait-state entry, and miscellaneous CPU instructions (`stap`, `ecag`, `spka`, `bpon`). Integration is with scheduler, ptrace, FPU, guarded storage, runtime instrumentation, fault handling, and lowcore; risks are the many architecture instruction wrappers and the mixture of task ABI, lowcore state, and PSW manipulation in one surface.
