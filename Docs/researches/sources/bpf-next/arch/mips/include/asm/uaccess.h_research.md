# Research: sources/bpf-next/arch/mips/include/asm/uaccess.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/uaccess.h`
- Main MIPS user-access implementation: `get_user/put_user`, raw copy helpers, clear-user, string-from-user, exception-table based fault recovery, and module-safe call stubs for assembly helpers.
- Important symbols: `TASK_SIZE_MAX`, `__UA_*` address-mode macros, `__get_data_asm/__put_data_asm`, 32/64-bit doubleword special cases, `raw_copy_{from,to}_user`, `__clear_user`, `strncpy_from_user`, `strnlen_user`; depends on `asm-eva.h`, `extable.h`, `access_ok`, and external asm routines.
- Risks/study notes: this file is highly ABI- and exception-path-sensitive; fixup sections and `__ex_table` entries are the fault-containment mechanism, and 32-bit vs 64-bit inline asm paths differ materially.
