# Research: sources/bpf-next/arch/powerpc/kernel/fadump.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/fadump.c`
Purpose: core PowerPC firmware-assisted dump orchestration, covering DT discovery, crash-memory reservation, dump registration/unregistration, capture-kernel bootargs, ELF/vmcore metadata, and sysfs/debugfs control; behavior splits heavily on `CONFIG_PRESERVE_FA_DUMP` and also uses `CONFIG_CMA`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_PROC_VMCORE`. Important symbols are the global `fw_dump`, `fadump_reserve_mem()`, `setup_fadump()`, `crash_fadump()`, ELF helpers like `fadump_populate_elfcorehdr()`, and the `fw_dump.ops->...` callback table that delegates platform-specific work to RTAS/OPAL backends discovered by `early_init_dt_scan_fw_dump()`. Dependencies/integration: memblock iteration/reservation, DT `reserved-ranges`, crash/vmcore plumbing, CMA, cpumasks, sysfs/debugfs, and crash notifier flow (`crash_kexec_post_notifiers = true`); risks/study notes are the large amount of stateful early-boot math, overlap/contiguity handling, command-line truncation, range folding/reallocation limits, and the fact that active-dump paths free/release preserved memory conditionally and must not expose stale `elfcorehdr_addr`.
