# Research: sources/bpf-next/arch/arm64/kernel/mte.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/mte.c`
Purpose: arm64 MTE kernel/userspace support: page-tag initialization, kernel mode enablement, per-task user mode policy, ptrace tag access, suspend handling, and sysfs default-mode control. Important symbols are per-CPU `mte_tcf_preferred`, static key `mte_async_or_asymm_mode`, page/tag helpers like `mte_sync_tags()` and `memcmp_pages()`, task policy functions `set_mte_ctrl()/get_mte_ctrl()`, context hooks `mte_thread_init_user()/mte_thread_switch()/mte_cpu_setup()`, and ptrace/tag-copy helpers. Dependencies include MTE sysregs, page/folio tag metadata, KASAN HW tags, task thread state, ptrace permissions, and sysfs per-CPU device files. Integration role: it connects MM/page-table semantics, task ABI (`prctl`), ptrace, and CPU setup into one coherent tagging subsystem. Risks are subtle ordering/barrier requirements around tag visibility and `TFSR_EL1`, task-vs-CPU preference resolution, and remote tag access permission/partial-copy edge cases. Study notes: first separate EL1 kernel-tag-check configuration from EL0 userspace tag policy; they are handled by different code paths.
