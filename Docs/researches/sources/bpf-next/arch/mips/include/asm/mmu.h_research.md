# Research: sources/bpf-next/arch/mips/include/asm/mmu.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/mmu.h`
Purpose: defines `mm_context_t`, the MIPS per-`mm_struct` architectural MMU context payload.

Important symbols/configuration:
- Union of `u64 asid[NR_CPUS]` and `atomic64_t mmid` supports either per-CPU ASIDs or a global MMID scheme.
- `vdso` stores per-mm VDSO mapping state.
- Branch-delay emulation support fields: `bd_emupage_lock`, `bd_emupage_allocmap`, `bd_emupage_queue`.

Dependencies:
- Uses `linux/atomic.h`, `linux/spinlock.h`, `linux/wait.h`; expects `NR_CPUS` and `u64` from broader kernel headers.

Integration role:
- Embedded in `mm_struct->context`; consumed by context-switch and TLB management code in `mmu_context.h` and likely FP branch-delay emulation code.

Risks:
- The ASID/MMID union means code must branch on CPU capability correctly; reading the wrong member would be invalid.
- Emulation-page allocation state is shared mutable state and relies on the lock/waitqueue discipline outside this file.

Study notes:
- This header is mostly data layout; pair it with `mmu_context.h` to see lifetime and mutation rules.
