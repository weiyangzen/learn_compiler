# Research: sources/bpf-next/kernel/debug/kdb/kdb_bp.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_bp.c`
Purpose: architecture-independent KDB breakpoint command handling, including software/hardware breakpoint creation, enable/disable/clear, and single-step interaction.

Important symbols/configuration:
- Global table `kdb_breakpoints[KDB_MAXBPT]`.
- Core helpers: `_kdb_bp_install()`, `_kdb_bp_remove()`, `kdb_bp_install()`, `kdb_bp_remove()`.
- User commands: `bp`, `bph`, `bl`, `bc`, `be`, `bd`, `ss`, registered in `kdb_initbptab()`.

Dependencies/integration:
- Uses KGDB breakpoint helpers for software breakpoints and `arch_kgdb_ops` for hardware breakpoints.
- Interacts with KDB session state bits like `DOING_SS` and `SSBPT`.

Risks:
- Delayed breakpoint logic around single-step is subtle and stateful.
- Hardware-breakpoint type parsing is limited and shares address-space conflict checks with software breakpoints.

Study notes:
- Distinguish KDB’s breakpoint table from KGDB’s lower-level `kgdb_break[]`; KDB is a frontend policy layer over those primitives.
