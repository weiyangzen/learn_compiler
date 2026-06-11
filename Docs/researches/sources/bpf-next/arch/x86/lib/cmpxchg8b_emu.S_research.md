# Research: sources/bpf-next/arch/x86/lib/cmpxchg8b_emu.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/cmpxchg8b_emu.S`
Provides two 64-bit compare-exchange emulators on 32-bit halves: `cmpxchg8b_emu` for plain memory when `CONFIG_X86_CX8` is absent, and `this_cpu_cmpxchg8b_emu` for percpu memory unless `CONFIG_UML`. Both disable interrupts, compare low/high halves, store conditionally, and communicate success through ZF in flags. Integration role is hardware fallback for atomic/percpu primitives. Study note: like the 16-byte emulator, it is explicitly not NMI-safe and not a substitute for full SMP atomic instructions.
