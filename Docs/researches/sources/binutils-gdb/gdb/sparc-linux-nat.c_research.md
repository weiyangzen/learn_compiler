# Research: sources/binutils-gdb/gdb/sparc-linux-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-linux-nat.c`
Linux/SPARC native target glue: subclasses `linux_nat_target` to delegate register fetch/store to generic SPARC native helpers. `supply_gregset`/`fill_gregset` and FP equivalents bind Linux `prgregset_t`/`prfpregset_t` layouts to `sparc32_*` mapping helpers, while `INIT_GDB_FILE` selects `sparc32_bsd_fpregmap`, assigns `linux_target`, and registers the inferior child target. Integration role is thin OS binding over shared SPARC ptrace/register-window logic; risk is that correctness depends on global `sparc_*map` initialization order matching the active ABI.
