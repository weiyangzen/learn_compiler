# Research: sources/bpf-next/arch/x86/include/asm/percpu.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/percpu.h`
Implements x86 per-CPU access model using GS/FS segment overrides or named address spaces, plus extensive inline asm for raw/this_cpu reads, writes, arithmetic, cmpxchg, stable reads, and early per-CPU storage. Depends on SMP, compiler support for named address spaces, `ALTERNATIVE`, and CX8/CX16 emulation hooks. Integration role: core low-latency primitive for per-CPU state, preemption counters, current task, and countless hot paths. Risks: heavily ABI-sensitive asm; 32-bit vs 64-bit atomics and `BUILD_VDSO32_64` constraints are easy places to misuse.
