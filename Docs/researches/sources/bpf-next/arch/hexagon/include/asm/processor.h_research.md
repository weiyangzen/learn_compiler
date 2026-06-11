# Research: sources/bpf-next/arch/hexagon/include/asm/processor.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/processor.h`
Purpose: process/thread-architecture definitions. Key items: `thread_struct` only stores `switch_sp`, `cpu_relax()` maps to `__vmyield()`, `TASK_UNMAPPED_BASE` biases mmap placement, `task_pt_regs()` locates the trap frame, and `hexagon_switch_stack` defines callee-saved context layout for assembly switching. Dependencies/integration: tied to `mem-layout.h`, `registers.h`, `hexagon_vm.h`, and `asm-offsets.c`/`vm_switch.S`. Risks/study: the switch-stack ABI is tightly coupled to assembly offsets; comments note ABI evolution from older to newer compiler conventions.
