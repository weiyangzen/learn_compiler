# Research: sources/bpf-next/arch/powerpc/include/asm/processor.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/processor.h`
Purpose: core CPU/thread-state definition header for PowerPC, covering per-thread architectural state, register-file save areas, task start/setup helpers, idle hooks, and miscellaneous arch utilities.

Important symbols/configuration: FP/VR state structs, `struct thread_struct`, `INIT_THREAD`, `TS_FPRWIDTH`/offset macros, `DEFAULT_PPR`, thread control fields for FPU/Altivec/VSX/SPE/TM/PMU/DEXCR, and helpers like `prefetch()`, `prefetchw()`, `spin_begin()/spin_cpu_relax()/spin_end()`.

Dependencies: VDSO processor defs, `reg.h`, `thread_info`, `ptrace`, hw breakpoint APIs, and many config-conditional platform headers.

Integration role: this is the central ABI between scheduler, signal/ptrace, exception entry, lazy register save/restore, transactional memory, and low-level CPU idle/spin behavior.

Risks: structure layout is highly config-fragmented and must remain in sync with assembly/context-switch code; fields like `regs`, checkpoint state, and lazy-load flags are subtle. `spin_*` behavior differs on ISA 3.1 via feature patching.

Study notes: `thread_struct` carries both live and checkpointed TM state; `NET_IP_ALIGN` is forced to `0` on PPC64 due to expensive unaligned DMA; `ARCH_MIN_TASKALIGN` is 16.
