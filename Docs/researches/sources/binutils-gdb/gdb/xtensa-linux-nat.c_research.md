# Research: sources/binutils-gdb/gdb/xtensa-linux-nat.c

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/xtensa-linux-nat.c`
- Purpose: Xtensa GNU/Linux native target for GDB. It subclasses `linux_nat_target` and implements register fetch/store over `ptrace`, including Xtensa-specific extended registers.
- Important symbols: `xtensa_linux_nat_target::{fetch_registers,store_registers}`, `fill_gregset`, `supply_gregset_reg`, `fetch_gregs`/`store_gregs`, `fetch_xtregs`/`store_xtregs`, `ps_get_thread_area`, and init-time `xtreg_lo`/`xtreg_high` range calculation.
- Dependencies: GDB regcache/gdbarch APIs, Linux native target plumbing, `PTRACE_GETREGS`/`SETREGS`, Xtensa-only `PTRACE_GETXTREGS`/`SETXTREGS`, `xtensa_elf_gregset_t` from `gregset.h`, and the compiled-in table from `xtensa-xtregs.c`.
- Integration role: bridges kernel register layouts to GDB cooked/raw register numbers; Linux thread-db TLS lookup uses `ps_get_thread_area` and `threadptr`.
- Risks: FP regset hooks are stubbed out; extended-reg support is table-driven but hardcoded; `a0..a15` alias mapping depends on `windowbase` math being correct; failures are surfaced only through `perror_with_name`.
