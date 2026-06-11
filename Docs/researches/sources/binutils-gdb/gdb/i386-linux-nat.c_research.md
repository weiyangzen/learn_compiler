# Research: sources/binutils-gdb/gdb/i386-linux-nat.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-linux-nat.c`
- Purpose: native GNU/Linux i386 live-debugging backend for ptrace register access, TLS register handling, libthread_db thread area queries, and Linux-specific resume behavior.
- Important symbols: `i386_linux_nat_target`; fallback single-register `fetch_register`/`store_register`; bulk `supply_gregset`/`fill_gregset` and `supply_fpregset`/`fill_fpregset`; `fetch_xstateregs`/`store_xstateregs`; `fetch_fpxregs`/`store_fpxregs`; `ps_get_thread_area`; `low_resume`.
- Dependencies: Linux ptrace APIs (`PTRACE_GETREGS`, `GETFPREGS`, `GETFPXREGS`, `GETREGSET`, `SYSCALL`, `SINGLESTEP`), `i386-linux-tdep.h` register numbers and offsets, `i387-tdep.h`, `x86-linux-nat.h`, TLS helpers from `nat/i386-linux.h`.
- Integration role: registered as `linux_target` and added as an inferior child target; live-native half of the Linux i386 support stack.
- Risks: many runtime capability fallbacks (`have_ptrace_getregs`, `have_ptrace_getfpxregs`, `have_ptrace_getregset`) produce complex control flow; the sigreturn single-step workaround edits saved signal context memory and depends on exact syscall/trampoline semantics.
- Study notes: fetch/store order is `GP regs -> XSAVE -> FPX -> legacy FP`, with TLS special-cased; this file is where kernel API reality is normalized into GDB’s regcache.
