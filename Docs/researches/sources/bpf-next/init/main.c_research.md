# Research: sources/bpf-next/init/main.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/main.c`
- Purpose: central kernel boot path from `start_kernel()` through initcall execution and spawning PID 1. It owns command-line parsing, initrd/bootconfig consumption, subsystem bring-up ordering, and final handoff to userspace init.
- Important symbols: `start_kernel()`, `rest_init()`, `kernel_init()/kernel_init_freeable()`, command-line handlers (`early_param`, `__setup`), initcall execution (`do_one_initcall`, `do_initcalls`), bootconfig helpers, and init process selection (`run_init_process`, `/init`, `/sbin/init`, etc.).
- Dependencies/integration: ties together architecture hooks, memblock, async init, initramfs wait (`wait_for_initramfs()`), KUnit (`kunit_run_all_tests()`), integrity key loading, and strict RWX finalization.
- Risks/study notes: ordering is the main invariant; many branches are config-gated (`CONFIG_BOOT_CONFIG`, `CONFIG_BLK_DEV_INITRD`, tracing, randomize-kstack, strict RWX). Unknown boot options are intentionally forwarded to userspace unless filtered by specific heuristics.
