# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.S`
Large pregenerated assembly plus hand-edited DWARF CFI/loc/debug sections for a test where one middle frame (`func2`) has invalid stack-unwind data. Important symbols are the call chain `func1`..`func5`, `breakpt`, `make_invalid_ptr`, and especially the `func2` FDE using `DW_CFA_def_cfa_expression` that dereferences `%rdi`. Dependencies include raw `.debug_frame`, `.eh_frame`, `.debug_info`, `.debug_loc`, and syscalls/assert helpers compiled in. Integration role is to verify GDB backtrace resilience when unwind info points into unmapped memory. Main risk is extreme brittleness: any address/layout mismatch breaks the intended malformed-CFI scenario, so the key study target is the custom FDE for `func2`.
