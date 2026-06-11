# Research: sources/binutils-gdb/gdb/m68k-linux-nat.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m68k-linux-nat.c`
- Purpose: native GNU/Linux m68k live-register support, with ptrace fallback paths and TLS thread-area hook for `libthread_db`.
- Important symbols: `m68k_linux_nat_target`, `regmap`, `fetch_register`, `store_register`, `old_fetch_inferior_registers`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`, `ps_get_thread_area`.
- Register access: prefers `PTRACE_GETREGS/SETREGS` and `GETFPREGS/SETFPREGS`, but can fall back to peeking/poking `struct user` slots one register at a time if `GETREGS` is unsupported.
- ABI details: `regmap` aligns GDB regs with Linux ptrace slots; FP registers are 12-byte 68881-style values plus 3 FP control words.
- Dependencies: `linux-nat`, `gregset.h`, `gdb_proc_service.h`, `m68k-tdep.h`, `inf-ptrace`, Linux ptrace/user/procfs headers.
- Integration role: supplies the live-process half of Linux m68k debugging and exports `ps_get_thread_area` for thread-local storage support.
- Risks: ptrace buffers are again passed as `(int)&regs`; fallback support depends on `struct user` slot numbering; runtime toggling of `have_ptrace_getregs` changes behavior after an `EIO`.
- Study notes: compare live register conversions here with core/unwind logic in `m68k-linux-tdep.c`; both must agree on register ordering.
