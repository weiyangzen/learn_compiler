# Research: sources/bpf-next/arch/arm/kernel/ptrace.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/ptrace.c`
- Purpose: ARM ptrace implementation, including register access, software break hooks, VFP/iWMMXt/HW-breakpoint regsets, and syscall-trace integration.
- Important symbols/config: register offset tables/query helpers, `ptrace_read_user()`/`ptrace_write_user()`, break hooks for ARM/Thumb/Thumb2 undefined opcodes, HW breakpoint translation helpers, regset handlers (`gpr_get/set`, `vfp_get/set`), `arch_ptrace()`, syscall trace entry/exit.
- Dependencies: regset core, perf HW breakpoints, undef hooks, ptrace/seccomp/audit/tracepoints, VFP/iWMMXt helpers.
- Integration role: exposes legacy `PTRACE_*` requests and ELF regsets, maps ptrace HBP virtual numbering onto perf events, and reports syscall stop events to tracers.
- Risks: many ABI surfaces coexist; user register writes are accepted only if `valid_user_regs()` passes; HBP address/control split and virtual numbering are non-obvious.
- Study notes: negative HBP numbers denote watchpoints, positive denote breakpoints, and register number `0` returns packed resource info instead of a real register.
