# Research: sources/bpf-next/arch/powerpc/include/asm/ptrace.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ptrace.h`
Purpose: PowerPC saved-register layout and core register-manipulation helpers for exceptions, syscalls, ptrace, and tracing.

Important symbols/configuration: `struct pt_regs`, stack-frame sizing macros, trap decoding (`TRAP`, `trap_is_syscall`, `trap_norestart`), return register setters, syscall success/value helpers, `current_pt_regs()`, and register/stack accessors for kprobes/tracing.

Dependencies: UAPI ptrace layout, `reg.h`, `paca`, thread flags, task stack helpers, and many config-conditioned fields (`KUAP`, `PKEY`, BookE MAS state).

Integration role: defines the canonical interrupt/syscall frame ABI between assembly entry code and C handlers, while providing safe helpers to mutate return state and inspect kernel arguments/registers.

Risks: struct layout must remain aligned and synchronized with assembly offsets; 32/64-bit and feature-conditioned trailing fields complicate any out-of-tree consumer assumptions. Trap word low bits are overloaded as flags, so raw `trap` is not the vector number.

Study notes: syscall return semantics differ for SCV vs classic syscall trap; `set_return_regs_changed()` invalidates cached SRR/HSRR state in `paca` on Book3S/64 when return state is modified.
