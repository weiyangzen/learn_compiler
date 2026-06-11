# Research: sources/binutils-gdb/gdb/ia64-linux-tdep.c

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/ia64-linux-tdep.c`
- Purpose: IA-64 GNU/Linux ABI glue for sigtramp detection, signal-context register addressing, PC writes, core-regset description, shared-library/TLS setup, and SystemTap operand parsing hints.
- Important symbols/configuration: `GATE_AREA_START`, `GATE_AREA_END`, `IA64_LINUX_SIGCONTEXT_OFFSET`, `ia64_linux_pc_in_sigtramp`, `ia64_linux_sigcontext_register_address`, `ia64_linux_write_pc`, `ia64_linux_stap_is_single_operand`, `ia64_linux_gregmap`, `ia64_linux_fpregmap`, `ia64_linux_iterate_over_regset_sections`, `ia64_linux_init_abi`.
- Signal handling is based on the IA-64 “gate page”: sigtramp PCs are recognized by address range, and signal-context register locations are computed from a sigcontext pointer found at `sp + 16`.
- `ia64_linux_write_pc` deliberately clears `r10` after setting PC so interrupted system calls are not restarted when GDB is setting up inferior calls.
- Core-file support uses `regcache_map_entry` tables for `.reg` and `.reg2`, with special post-processing to force `fr0 = 0` and `fr1 = 1.0` regardless of recorded contents.
- Dependencies: `ia64-tdep.h`, arch utils, Linux ABI helpers, SVR4 solib support, `regset.h`, integer extract/store helpers.
- Integration role: plugs Linux-specific behavior into `gdbarch` by installing sigcontext decoding, sigtramp recognition, write-PC semantics, shared-library trampoline skipping, TLS module lookup, regset iteration, and SystemTap register syntax helpers.
- Risks: sigcontext offsets and gate-page bounds are ABI constants; only a subset of registers is recoverable from sigcontext; `IA64_LINUX_SIGCONTEXT_OFFSET` is defined but not used in visible code, which is worth checking against adjacent implementation.
- Study notes: this file is mostly OSABI configuration. The standout behavior is the syscall-restart avoidance in `ia64_linux_write_pc`, which explains a Linux-specific correctness hack during inferior calls.
