# Research: sources/bpf-next/arch/sh/include/asm/syscall_32.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/syscall_32.h`
- Purpose/key symbols: SH syscall tracing/introspection helpers: syscall number get/set, error/return handling, argument get/set order, and audit arch value.
- Dependencies/integration/risks: Encodes SH userspace calling convention explicitly: syscall number in `r3`, args in `r4,r5,r6,r7,r0,r1`, return in `r0`. Risk is ABI sensitivity and the explicit note that rollback is unimplemented.
