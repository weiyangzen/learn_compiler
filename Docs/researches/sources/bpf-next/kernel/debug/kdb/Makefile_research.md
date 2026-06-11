# Research: sources/bpf-next/kernel/debug/kdb/Makefile

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/kdb/Makefile`
Purpose: build rules for KDB sources and generated command table.

Important symbols/configuration:
- Builds `kdb_io.o`, `kdb_main.o`, `kdb_support.o`, `kdb_bt.o`, `gen-kdb_cmds.o`, `kdb_bp.o`, `kdb_debugger.o`, plus optional `kdb_keyboard.o`.
- Generates `gen-kdb_cmds.c` from `kdb_cmds` using an AWK script.

Dependencies/integration:
- The generator emits `kdb_cmds[]` strings compiled into the KDB subsystem.

Risks:
- Build-time code generation means changes to `kdb_cmds` affect compiled command help/registration indirectly.

Study notes:
- The AWK rule is the only nontrivial logic here; it synthesizes static `__initdata` command strings.
