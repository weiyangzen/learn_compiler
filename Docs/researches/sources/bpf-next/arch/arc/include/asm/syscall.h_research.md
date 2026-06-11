# Research: sources/bpf-next/arch/arc/include/asm/syscall.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/syscall.h`
ARC syscall tracing/access helpers. It extracts syscall number from `r8` only when in user-mode trap state, rolls back `r0` to `orig_r0`, gets/sets return values and arguments, and reports audit arch IDs based on ISA/endian config. Integration role is ptrace/seccomp/audit compatibility. Study note: argument walking assumes the ARC syscall ABI packs six args downward from `r0`.
