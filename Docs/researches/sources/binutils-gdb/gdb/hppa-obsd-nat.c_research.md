# Research: sources/binutils-gdb/gdb/hppa-obsd-nat.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-obsd-nat.c`
- Purpose: native OpenBSD/HPPA ptrace backend for live register fetch/store.
- Important symbols: `hppa_obsd_nat_target`; `hppaobsd_supply_gregset`/`collect_gregset`; `hppaobsd_supply_fpregset`/`collect_fpregset`.
- ABI/configuration: supports two observed `struct reg` layouts: older small layout and newer larger layout (`sizeof(struct reg) >= 46 * 4`); GPR `r0` is synthesized as zero on supply.
- Dependencies/integration: depends on OpenBSD ptrace requests and HPPA register numbering; uses `obsd_nat_target` base.
- Risks: `store_registers` uses `pid` in ptrace calls without a visible local declaration in that function, which is a concrete compile-time or scope bug in the shown code; mixed old/new `struct reg` handling increases maintenance sensitivity.
- Study notes: the split on `sizeof(struct reg)` mirrors the core-file compatibility logic in `hppa-obsd-tdep.c`.
