# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-minsym-in-cu.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-minsym-in-cu.S`
This file defines real symbols `main` and `func2`, but the CU’s only subprogram DIE is `main` with `DW_AT_ranges` covering a slightly odd range list. Important details are the `SYMBOL` macro for prefixes, `.debug_ranges` entries that stop at `Lend_main - 1` and include a tiny extra span, and a CU-level low/high PC covering both functions. Integration role is to test minimal-symbol interaction when a function is or is not represented within CU ranges. Study note: the ranges are deliberately “slightly more interesting” to perturb address-map logic.
