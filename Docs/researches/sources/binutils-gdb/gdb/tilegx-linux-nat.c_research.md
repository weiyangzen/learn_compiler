# Research: sources/binutils-gdb/gdb/tilegx-linux-nat.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tilegx-linux-nat.c`
Purpose: native GNU/Linux ptrace backend for TILE-Gx register fetch/store. Important symbols/config: `tilegx_linux_nat_target`, `regmap`, `supply_gregset`, `fill_gregset`, and overrides `fetch_registers`/`store_registers`; there are stubs for FP regsets because TILE-Gx exposes none here. Dependencies: `linux_nat_target`, `ptrace`, `elf_gregset_t`, `regcache`, and proc-service/corefile register-set conventions. Integration: plugs the native target into `linux_target` so live inferiors can exchange register state with GDB. Risks/study notes: `regnum` is ignored and whole gregsets are always transferred; the mapping assumes kernel `struct user`/ELF register layout stability, with PC specially remapped from slot 56 to GDB slot 64.
