# Research: sources/binutils-gdb/sim/rx/gdb-if.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/gdb-if.c`
- Purpose: GNU sim/GDB adapter for RX minisim.
- Important symbols/config: singleton `sim_state`; `sim_open` initializes memory/registers and debugger error policy; `build_swap_list` tracks code sections needing extra word swap in big-endian mode; `sim_load`/`sim_create_inferior`; memory/register bridge routines; `sim_resume`; `sim_do_command`.
- Dependencies/integration: depends on `rx_load`, `mem`, `cpu`, `syscalls`, `trace`, and `err`; big-endian instruction/data asymmetry is handled jointly with loader comments and memory read/write XOR-swaps.
- Risks/study notes: only one instance is supported; memory accesses at address 0 short-read rather than fault in `sim_read`; error stops are inferred from `execution_error_get_last_error`; register fetch/store code is large and hand-mapped, so omissions are easy.
