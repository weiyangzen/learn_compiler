# Research: sources/elfutils/backends/x86_64_initreg.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_initreg.c`
- Purpose: Reads live x86-64 thread registers through `ptrace` and exports them in DWARF order.
- Key symbols: `x86_64_set_initial_registers_tid` uses `PTRACE_GETREGS` on `struct user_regs_struct`, copies 17 registers into `dwarf_regs[]` in backend register order (`rax`, `rdx`, `rcx`, ... `rip`), then calls `setfunc(0, 17, dwarf_regs, arg)`.
- Dependencies/integration/risks: Depends on Linux/x86-64 host headers and ptrace support. Integration role is live unwinding bootstrap. Risk is host-gated compilation: function always exists but returns `false` off Linux/x86-64, so callers must handle lack of support.
