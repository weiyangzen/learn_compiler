# Research: sources/binutils-gdb/gdb/mips-netbsd-nat.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-netbsd-nat.c`
- Purpose: NetBSD native ptrace backend for MIPS register fetch/store.
- Important symbols: `mips_nbsd_nat_target` overrides `fetch_registers` and `store_registers`; `getregs_supplies` defines which regnums are covered by `PT_GETREGS`.
- Integration role: uses NetBSD ptrace requests (`PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`) and delegates layout translation to `mipsnbsd_supply_reg`, `mipsnbsd_fill_reg`, `mipsnbsd_supply_fpreg`, and `mipsnbsd_fill_fpreg` from `mips-netbsd-tdep.c`.
- Dependencies: `<machine/reg.h>` kernel structs, `nbsd_nat_target`, and MIPS register numbering helpers.
- Risks: no partial-write optimization beyond the `getregs_supplies` split; fetching/storing FP state is keyed off `regno >= fp0`, so any sparse or nonstandard FP numbering would matter.
- Study notes: this file is intentionally thin; nearly all ABI knowledge is pushed into the NetBSD tdep file.
