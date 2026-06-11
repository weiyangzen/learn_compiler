# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame.S`
- Purpose: hand-authored DWARF describing one function with no frame base and another whose frame base is defined in terms of `DW_OP_fbreg`, creating a loop.
- Important symbols/configuration: CU spans `FUNC_NOFB_START`..`FUNC_LOOPFB_END`; `func_nofb_var` location is `DW_OP_fbreg 0` without any `DW_AT_frame_base`; `func_loopfb` has `DW_AT_frame_base = DW_OP_fbreg 0`, and its variable also uses `DW_OP_fbreg 0`.
- Dependencies/integration: depends on externally supplied code symbols `FUNC_NOFB_*` and `FUNC_LOOPFB_*`; stresses GDB frame-base evaluation and cycle detection.
- Risks/study notes: both missing-base and self-referential-base cases are intentionally invalid/hostile metadata.
