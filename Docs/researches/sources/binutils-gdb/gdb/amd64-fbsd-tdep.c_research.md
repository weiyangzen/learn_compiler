# Research: sources/binutils-gdb/gdb/amd64-fbsd-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-fbsd-tdep.c`
- Purpose: FreeBSD/amd64 ABI layer covering regset/core-note layouts, sigtramp unwinding, TLS address resolution, and core target description selection.
- Important symbols:
  - Register maps/regsets: `amd64_fbsd_gregmap`, `amd64_fbsd_segbases_regmap`, `amd64_fbsd_mcregmap`, exported `amd64_fbsd_gregset`.
  - Signal trampoline: `amd64_fbsd_sigframe_init` and `amd64_fbsd_sigframe` describe the `sys_sigreturn` stub and map `ucontext/mcontext`.
  - Core/xsave support: `amd64fbsd_core_read_description`, `amd64fbsd_{supply,collect}_xstateregset`, `amd64fbsd_iterate_over_regset_sections`.
  - TLS: `amd64fbsd_get_thread_local_address` reads `%fsbase` and delegates to `fbsd_get_thread_local_address`.
- Dependencies: FreeBSD/i386 tdep, tramp-frame and trad-frame frameworks, x86 XSAVE helpers, SVR4 solib/TLS link-map helpers.
- Integration role: registers FreeBSD AMD64 OSABI, extends generic amd64 ABI with FreeBSD-specific note sections and sigframe unwinder, and exposes TLS lookup.
- Risks: mcontext and sigframe offsets are layout-dependent; floating-point state in signal frames is explicitly not unwound yet, reducing fidelity for FP-heavy stops.
- Study notes: this file pairs with `amd64-fbsd-nat.c`: nat code handles live ptrace state, tdep handles ABI/core/signal semantics.
