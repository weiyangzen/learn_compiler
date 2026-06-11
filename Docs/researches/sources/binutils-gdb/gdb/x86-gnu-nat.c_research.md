# Research: sources/binutils-gdb/gdb/x86-gnu-nat.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-gnu-nat.c`
- Purpose: GNU Hurd/Mach native register and debug-register backend for x86 and x86-64.
- Important symbols: register-offset tables map GDB regnums onto Mach `i386_thread_state`; `x86_gnu_nat_target::fetch_registers`/`store_registers` bridge Mach thread state and `regcache`; `fetch_fpregs`/`store_fpregs` use `i387_*_fsave`; debug-register helpers use `i386_DEBUG_STATE`.
- Dependencies/integration: depends on Hurd thread/proc abstractions (`proc_get_state`, `inf_update_procs`, `inf_tid_to_thread`), Mach `thread_get_state`/`thread_set_state`, and generic x86 debug-register callbacks wired in `INIT_GDB_FILE`.
- Risks: `store_registers` contains a suspicious `memcpy(...)` in the “register changed after abort” check where a comparison is expected; as written, that condition will be truthy whenever reached, so the warning/update path looks unreliable. T-bit preservation is manual and easy to mishandle.
- Study notes: this is the most stateful x86 nat backend in the set because thread enumeration and register access go through Hurd/Mach layers rather than ptrace.
