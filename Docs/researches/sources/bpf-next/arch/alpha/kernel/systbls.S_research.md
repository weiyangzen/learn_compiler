# Research: sources/bpf-next/arch/alpha/kernel/systbls.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/systbls.S`
- Purpose: materializes `sys_call_table` in assembly from the generated `asm/syscall_table.h`.
- Important symbols/config: defines `__SYSCALL(nr, entry)` as `.quad entry`, exports `sys_call_table`, and includes `<asm/unistd.h>` plus the generated table header.
- Dependencies/integration/risk: completely build-generated; correctness depends on `syscall.tbl` and generated header shape matching the expected `__SYSCALL` macro contract.
