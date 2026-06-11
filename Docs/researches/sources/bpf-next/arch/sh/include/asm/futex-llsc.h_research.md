# Research: sources/bpf-next/arch/sh/include/asm/futex-llsc.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/futex-llsc.h`
- Purpose/key symbols: SH4A/SMP futex cmpxchg using load-linked/store-conditional (`movli.l`/`movco.l`) with `synco` barriers and MMU fixup support.
- Dependencies/integration/risks: Selected by `asm/futex.h` for SH4A SMP. Main risk is LL/SC retry-loop correctness and exception recovery around user memory faults.
