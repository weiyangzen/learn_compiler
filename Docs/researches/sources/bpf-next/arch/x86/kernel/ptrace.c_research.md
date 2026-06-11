# Research: sources/bpf-next/arch/x86/kernel/ptrace.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/ptrace.c`
- Purpose: x86 ptrace/regset implementation for native, ia32-compat, and x32 tasks, including debug register virtualization and regset/core-dump views.
- Important symbols/config: `regs_query_register_offset/name()`, `putreg()/getreg()`, `ptrace_{get,set}_debugreg()`, `ptrace_write_dr7()`, `arch_ptrace()`, compat helpers `putreg32()/getreg32()`, `task_user_regset_view()`, regset tables `x86_{32,64}_regsets[]`, `update_regset_xstate_info()`.
- Dependencies/integration: ties into perf hardware breakpoints (`register_user_hw_breakpoint`), FPU/xstate regset helpers, FS/GS base accessors from `process_64.c`, TLS helpers, signal delivery (`send_sigtrap`), and generic ptrace/regset infrastructure.
- Risks: ABI complexity is high. Segment register writes have architecture-specific validation; compat ptrace intentionally couples FS/GS selector writes with inferred base updates. The comment on `PTRACE_GETREGSET/PTRACE_SETREGSET` documents existing API ambiguity.
- Study notes: separate three layers: generic reg access, debug-register emulation via perf breakpoints, and regset view selection based on task bitness.
