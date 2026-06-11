# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-reg-undefined.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-reg-undefined.S`
- Purpose: GCC-generated x86_64 assembly hand-modified so `stop_frame`’s `.debug_frame` FDE marks registers 0 through 7 undefined.
- Important symbols/configuration: functions `stop_frame`, `first_frame`, `main`; `.debug_frame` new content is a sequence of `DW_CFA_undefined`; `.eh_frame` remains conventional; `.debug_loc` carries frame-base location lists.
- Dependencies/integration: companion C source explains intended semantics; GDB should respect undefined registers during unwinding without breaking other frame info.
- Risks/study notes: split between `.debug_frame` and `.eh_frame` is deliberate; tests debugger preference/behavior when debug-frame info is more hostile than unwind info.
