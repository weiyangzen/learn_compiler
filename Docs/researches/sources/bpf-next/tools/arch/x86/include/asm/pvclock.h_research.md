# Research: sources/bpf-next/tools/arch/x86/include/asm/pvclock.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/pvclock.h`
- Tools-side/paravirt clock helpers: exported read/resume/touch APIs plus inline read-side protocol helpers `pvclock_read_begin()`, `pvclock_read_retry()`, scaling via `pvclock_scale_delta()`, and cycle conversion in `__pvclock_read_cycles()`.
- Depends on `asm/barrier.h` and `pvclock-abi.h`; `CONFIG_PARAVIRT_CLOCK` gates the CPU0 virtual-address accessor. Risks: correctness depends on the version/retry protocol and the inline asm multiply path is only implemented for `__i386__` and `__x86_64__`. Study `pvclock_scale_delta()` and the memory barriers first.
