# Research: sources/binutils-gdb/gdb/mips64-obsd-nat.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mips64-obsd-nat.c`
- Purpose: OpenBSD/mips64 native register fetch/store layer using `ptrace(PT_GETREGS/PT_SETREGS)` for live inferiors.
- Important symbols/config: `mips64_obsd_nat_target`, `mips64obsd_supply_gregset`, `mips64obsd_collect_gregset`, and shorthand register macros mapping to embedded MIPS register numbers.
- Dependencies/integration: depends on OpenBSD `<machine/reg.h>` layout, `regcache`, `obsd_nat_target`, and the MIPS public register numbering from `mips-tdep.h`; installed via `add_inf_child_target`.
- Risks/study notes: FP registers are packed into the same `struct reg` buffer with a `+2` slot offset, so this code is tightly bound to kernel ABI layout. `fetch_registers` ignores `regnum` granularity and always reads the full register block.
