# Research: sources/binutils-gdb/gdb/ia64-linux-nat.c

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/ia64-linux-nat.c`
- Purpose: native GNU/Linux IA-64 target implementation for register access, hardware watchpoints, unwind-table transfer, and low-level stop handling.
- Important symbols/configuration: `ia64_linux_nat_target`, `u_offsets[]`, `ia64_register_addr`, `ia64_cannot_fetch_register`, `ia64_cannot_store_register`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`, watchpoint helpers, `ia64_linux_fetch_register`, `ia64_linux_store_register`, `xfer_partial`, `low_status_is_event`.
- `u_offsets[]` is the core ABI table mapping GDB register numbers to Linux `ptrace` offsets; many registers are marked `-1`, especially stacked general registers (`gr32`-`gr127`), predicate bits, and unavailable architectural state.
- Register fetch/store is word-at-a-time via `ptrace(PT_READ_U/PT_WRITE_U)`, with special synthesized handling for immutable registers like `gr0`, `fr0`, and `fr1`.
- Watchpoint support is IA-64-specific: it manages 4 debug-register pairs in `debug_registers`, programs them with `PT_DBR`, sets `PSR.DB` to enable hardware watchpoints, and sets `PSR.DD` after a hit so one instruction can step past the watchpoint.
- Dependencies: Linux nat/ptrace infrastructure, `ia64-tdep.h`, `gregset.h`, kernel headers (`asm/ptrace_offsets.h`, `sys/procfs.h`, `sys/user.h`), signal/wait/syscall APIs.
- Integration role: provides the concrete native target registered as `linux_target`, exposes unwind tables through `TARGET_OBJECT_UNWIND_TABLE` via `__NR_getunwind`, and bridges ptrace/kernel register formats into GDB regcache state.
- Risks: heavy dependence on Linux IA-64 kernel ABI offsets; some architectural state is intentionally unreadable/unwritable, especially `bspstore`; watchpoint slot allocation is simplistic and global; `xfer_partial` allocates the full unwind table on the stack with `alloca`.
- Study notes: the interesting parts are the distinction between architectural registers GDB can synthesize versus ptrace can expose, and the watchpoint PSR bit handling, which is specific to IA-64’s debug model.
