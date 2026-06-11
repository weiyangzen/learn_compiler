# Research: sources/binutils-gdb/gdbserver/linux-tic6x-low.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/linux-tic6x-low.cc`
- Purpose: Linux `gdbserver` low-level target backend for TI C6x. It binds ptrace register layouts, software breakpoint encoding, PC access, TLS lookup for `libthread_db`, and target-description selection.
- Important symbols/configuration: `tic6x_target` overrides `linux_process_target`; `TIC6X_NUM_REGS` caps ptrace-visible regs at 69; `tic6x_regmap_{c62x,c64x,c64xp}` encode kernel/user register ordering with endianness-specific tables; `tic6x_breakpoint` is chosen at runtime; `tic6x_read_description` caches per-`c6x_feature` tdescs and expedites `"A15"`/`"PC"`.
- Dependencies: `linux-low.h`, `arch/tic6x.h`, `tdesc.h`, `gdb_proc_service.h`, `nat/gdb_ptrace.h`, kernel `asm/ptrace.h`. `ps_get_thread_area` uses `PTRACE_GET_THREAD_AREA`.
- Integration role: `low_arch_setup` reads `CSR` via inline asm, derives CPU ID, selects regmap/breakpoint opcode/feature set, updates `tic6x_usrregs_info.regmap`, and assigns `current_process()->tdesc`. `tic6x_regsets` exposes general regs via `PTRACE_{GET,SET}REGS`.
- Risks: global mutable `tic6x_regmap` and `tic6x_breakpoint` are process-wide, so assumptions rely on homogeneous architecture per server instance; unknown CPU IDs hard-error; `union tic6x_register` assumes 32-bit register width.
- Study notes: trace the path `initialize_low_arch -> initialize_regsets_info`, then `low_arch_setup`, then regset fill/store helpers. The regmap `-1` entries define architecturally unavailable registers.
