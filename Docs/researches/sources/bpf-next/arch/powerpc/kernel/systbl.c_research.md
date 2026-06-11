# Research: sources/bpf-next/arch/powerpc/kernel/systbl.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/systbl.c`
- Purpose: builds the actual syscall dispatch arrays from generated headers.
- Important symbols/config: `sys_call_table[]`, optional `compat_sys_call_table[]`, `__SYSCALL` macro coercion, `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`.
- Dependencies: generated `<asm/syscall_table_32.h>` / `<asm/syscall_table_64.h>` from the Makefile and `syscall.tbl`, plus `syscall_fn` typedef from `asm/syscalls.h`.
- Integration role: this is the table consumed by `system_call_exception()` for native and compat dispatch.
- Risks: the non-wrapper path intentionally casts arbitrary handler signatures to a common type via `(void *)`; this relies on the surrounding calling convention being correct.
- Study notes: this file is tiny because almost all policy lives in the generated headers and the syscall exception dispatcher.
