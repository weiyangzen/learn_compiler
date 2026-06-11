# Research: sources/binutils-gdb/gdb/mips-fbsd-nat.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mips-fbsd-nat.c`
- Purpose: native FreeBSD/MIPS register fetch/store target.
- Important symbols/config: `mips_fbsd_nat_target` overrides `fetch_registers` and `store_registers`; helpers `getregs_supplies` and `getfpregs_supplies` define which register ranges come from `PT_GETREGS` vs `PT_GETFPREGS`.
- Dependencies: FreeBSD `ptrace`, machine register structs, generic FreeBSD native target base, regcache, and MIPS/FreeBSD register supply-collect helpers.
- Integration role: bridges ptrace register sets to GDB’s regcache for live native debugging on FreeBSD/MIPS, and registers itself with `add_inf_child_target`.
- Risks: relies on architecture-specific register numbering from `mips_regnum(gdbarch)` matching kernel register structs; partial register updates still fetch-modify-store whole kernel register blocks.
- Study notes: very focused file; the key detail is the split between GPR and FPR ptrace APIs and the reuse of shared `mips_fbsd_supply_*` / `collect_*` translators.
