# Research: sources/binutils-gdb/gdb/nat/x86-linux-dregs.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-linux-dregs.c`
Purpose: GNU/Linux-specific low-level implementation of x86 debug-register updates via `ptrace`. Important symbols: `x86_linux_dr_get`/`set` access `struct user::u_debugreg`; `update_debug_registers_callback` marks each LWP dirty and stops running LWPs; exported `x86_linux_dr_get_addr`, `x86_linux_dr_set_addr`, `x86_linux_dr_get_control`, `x86_linux_dr_set_control`, `x86_linux_dr_get_status`, `x86_linux_update_debug_registers`. Integration: plugs Linux into the generic `x86-dregs.c` policy layer. Risks/study notes: register writes are deferred until resume, not applied immediately; `x86_linux_update_debug_registers` zeroes DR7 before programming DR0-DR3 to work around older kernels; DR6 is cleared after watchpoint updates or watchpoint stops to avoid stale-hit confusion.
