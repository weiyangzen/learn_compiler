# Research: sources/binutils-gdb/gdb/sh-netbsd-nat.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sh-netbsd-nat.c`
Purpose: native NetBSD/sh register fetch/store target.

Important symbols: `sh_nbsd_nat_target` derives from `nbsd_nat_target`; `GETREGS_SUPPLIES` encodes which GDB registers `PT_GETREGS` covers; `fetch_registers` and `store_registers` round-trip through `ptrace` and `sh_corefile_{supply,collect}_regset`; `INIT_GDB_FILE` registers the native inferior target.

Dependencies: NetBSD `ptrace` and `<machine/reg.h>`, `inf-ptrace.h`, `netbsd-nat.h`, `regcache.h`, `sh-tdep.h`.

Integration role: host-native process debugging glue for NetBSD/sh, mapping kernel register structs to GDB regcache format.

Risks: only the general register set is handled here; floating-point coverage is absent in the visible code; correctness depends on the regmap matching NetBSD’s `struct reg`.

Study notes: compact example of reusing corefile regset mapping logic for live ptrace traffic.
