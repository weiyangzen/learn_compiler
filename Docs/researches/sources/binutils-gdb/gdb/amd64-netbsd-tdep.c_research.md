# Research: sources/binutils-gdb/gdb/amd64-netbsd-tdep.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-netbsd-tdep.c`
Purpose: NetBSD/amd64 OSABI layer for unwinding, signal trampolines, gregset layout, and shared-library conventions.

Important symbols/configuration:
- `amd64nbsd_sigtramp_p` defers signal-trampoline detection to `nbsd_pc_in_sigtramp`.
- `amd64nbsd_mcontext_addr` uses `%r15` as the entry-time `ucontext` pointer and a fixed `+56` offset to `mcontext`.
- `amd64nbsd_r_reg_offset` is the NetBSD amd64 gregset mapping.
- `amd64nbsd_init_abi` sets `jb_pc_offset`, sigtramp hooks, sigcontext register layout, and SVR4 solib ops.

Dependencies/integration:
- Builds on `amd64_init_abi`, then `nbsd_init_abi`.
- Registered for `GDB_OSABI_NETBSD` in `INIT_GDB_FILE`.

Risks:
- Signal-context recovery is entirely ABI-offset-based.
- Native code assumes `ARRAY_SIZE(amd64nbsd_r_reg_offset) == AMD64_NUM_GREGS`.

Study notes:
- Compared with Linux/OpenBSD, NetBSD signal unwinding is simpler here because a helper identifies sigtramps and `%r15` carries `ucontext`.
