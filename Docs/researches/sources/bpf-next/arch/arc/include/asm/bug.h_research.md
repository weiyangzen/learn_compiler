# Research: sources/bpf-next/arch/arc/include/asm/bug.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/bug.h`
ARC bug/oops hooks. It declares register/stack dump helpers and defines `BUG()` as a warning plus `__builtin_trap()`, then enables generic bug infrastructure with `HAVE_ARCH_BUG`. Integration role is arch-specific diagnostics. Risk: `BUG()` is intentionally fatal and does not encode extra trap metadata.
