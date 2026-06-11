# Research: sources/bpf-next/arch/riscv/kernel/suspend.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/suspend.c`
Architecture CPU-suspend support and SBI suspend integration. `suspend_save_csrs()` / `suspend_restore_csrs()` preserve machine state not handled by the assembly save/restore path, including `ENVCFG`, trap CSRs, timer compare CSRs, and `SATP`.

`cpu_suspend()` is the core wrapper: it saves CSRs, pauses function-graph tracing, invokes `__cpu_suspend_enter()`, calls a provided finisher if the save path returns nonzero, then restores tracing and CSRs. With `CONFIG_RISCV_SBI`, the file also wires system suspend (`SBI_EXT_SUSP`) into `platform_suspend_ops`, and hart suspend (`SBI_EXT_HSM_HART_SUSPEND`) into `riscv_sbi_hart_suspend()`.

Integration role is between generic suspend and the assembly entry code plus SBI firmware. Risks include the split save/restore contract between C and assembly and version/extension checks for SBI suspend support.
