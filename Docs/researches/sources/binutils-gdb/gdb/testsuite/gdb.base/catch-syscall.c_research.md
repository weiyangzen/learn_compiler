# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/catch-syscall.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/catch-syscall.c`
Purpose: ordered syscall trace target for `catch syscall`. Key symbols/config: exported globals holding syscall numbers (`close_syscall`, `read_syscall`, etc.), architecture-specific `unknown_syscall`, runtime flag `do_execve`. Dependencies/integration: Linux syscall layer via headers and direct `syscall()`, plus `vfork`/`_exit`; comment warns syscall set/order must stay aligned with `catch-syscall.exp`. Risks/study notes: strongly ABI-sensitive across architectures and kernel configs; `vfork` is chosen specifically for no-MMU targets.
