# Research: sources/bpf-next/arch/parisc/include/uapi/asm/ptrace.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/ptrace.h`
Purpose: PA-RISC ptrace and register-state UAPI.

Important symbols/configuration:
- `struct pt_regs` documents syscall-stack register layout; comments warn GDB/strace depend on offsets.
- `struct user_regs_struct` is the modern user-visible GPR state for `NT_PRSTATUS` / `PTRACE_GETREGS`.
- `struct user_fp_struct` covers FP regs.
- Defines ptrace op numbers such as `PTRACE_SINGLEBLOCK`, `PTRACE_GETREGS`, `PTRACE_SETREGS`.

Dependencies/integration:
- Used by ptrace, ELF core notes, audit/perf register mapping.

Risks/study notes:
- Comments explicitly mark `pt_regs` layout as compatibility-sensitive.
- Any offset change breaks tooling.
