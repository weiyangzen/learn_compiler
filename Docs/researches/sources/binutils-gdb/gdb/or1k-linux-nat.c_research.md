# Research: sources/binutils-gdb/gdb/or1k-linux-nat.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/or1k-linux-nat.c`
Purpose: native GNU/Linux OpenRISC register access layer using `PTRACE_GETREGSET`/`SETREGSET`. Important symbols: `or1k_linux_nat_target`, `supply_gregset_regnum`, `fill_gregset`, empty FP helpers, `read_description`, and `INIT_GDB_FILE (or1k_linux_nat)` installing the target. Dependencies/integration: extends `linux_nat_target`, relies on OR1K register-number constants, ELF `NT_PRSTATUS`, and regcache supply/collect paths. Risks/study notes: only GPR/NPC access is supported; special-purpose registers are intentionally excluded for security reasons, and FP handling is a no-op because OR1K FP regs alias GPRs here.
