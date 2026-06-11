# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-op-out-param.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-op-out-param.S`
- Purpose: hand-built DWARF/x86_64 testcase for parameters that are described in registers, then become unavailable because an inner frame marks those registers undefined.
- Important symbols/configuration: `main` seeds marker values into `rbx/rcx/rdx/rsi/rdi`; four test functions (`int_param_single_reg_loc`, `struct_param_single_reg_loc`, `struct_param_two_reg_pieces`, `int_param_two_reg_pieces`) all call `breakpt`; `.debug_frame` FDE for `breakpt` emits `DW_CFA_undefined` for DWARF regs `2/4/5`; `.debug_info` encodes parameter locations with `DW_OP_regN` and `DW_OP_piece`.
- Dependencies/integration: tightly coupled to GDB’s DWARF frame unwinding, register numbering, and parameter printing logic; comments explicitly note reliance on current GDB “next register” behavior for struct flow.
- Risks/study notes: architecture-specific and brittle because DWARF register numbers and GDB register ordering differ; the single-register struct cases intentionally depend on behavior described as a GDB bug/workaround.
