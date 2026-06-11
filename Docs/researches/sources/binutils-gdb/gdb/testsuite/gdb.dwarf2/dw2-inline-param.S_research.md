# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-param.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-param.S`
This assembly overlays a hand-written DWARF model onto the labeled code from `dw2-inline-param-main.c`. Key DIEs are a `main` subprogram with child formal parameter `mainparam`, then an inlined subroutine `func` spanning `block_start`..`block_end` with its own parameter `funcparam`; both parameters intentionally lack types/locations beyond names. Integration role is to check how GDB exposes parameters in inline contexts even when metadata is skeletal. Risk/study note: the DWARF is structurally valid but semantically sparse, so debuggers must not assume normal parameter completeness.
