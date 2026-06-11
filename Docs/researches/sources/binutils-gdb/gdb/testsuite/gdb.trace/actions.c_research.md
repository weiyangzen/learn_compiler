# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/actions.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/actions.c`
Purpose: rich trace action testbed covering globals, arrays, structs, unions, recursion, locals, and a fast tracepoint label. Important symbols: many `gdb_*` globals, `gdb_recursion_test_ptr`, `gdb_c_test`, `gdb_asm_test`, `FAST_TRACEPOINT_LABEL(fast_tracepoint_loc)`. Dependencies/role: includes `trace-common.h`; populates complex data, recurses through a function pointer to force global-entry breakpoints, then clears state so collected trace data differs from final memory. Risks/study notes: comments explain PPC64LE global-entry behavior; the file is explicitly designed for collection semantics, not runtime usefulness.
