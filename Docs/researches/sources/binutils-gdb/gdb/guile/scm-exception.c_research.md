# Research: sources/binutils-gdb/gdb/guile/scm-exception.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-exception.c`
- Purpose: central exception bridge between Guile and GDB, modeling Scheme-side failures as `<gdb:exception>` smobs and converting native `gdb_exception` values into Scheme errors.
- Important symbols: `exception_smob`, exported constructors/accessors (`make-exception`, `exception-key`, `exception-args`), special keys like `gdb:error`, `gdb:memory-error`, `gdb:user-error`, `gdb:invalid-object-error`, and `gdb:with-stack`.
- Dependencies/integration: relies on Guile `throw` semantics, lazy lookup of Scheme printers `%print-exception-message` and `%print-exception-with-stack`, and current `gdbscm_print_excp` style for stack printing behavior.
- Risks/study notes: this file defines the error vocabulary used across the Guile bridge, so callers depend on its key conventions; printing paths intentionally avoid recursive exception machinery when printers themselves fail; exception-count tracking is only for diagnostics/perf monitoring.
