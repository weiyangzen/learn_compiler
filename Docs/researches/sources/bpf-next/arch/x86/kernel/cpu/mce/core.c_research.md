# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/core.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/core.c`
- Purpose: central x86 machine-check subsystem: record creation/logging, #MC exception path, polling path, CPU rendezvous for broadcast MCEs, panic logic, timers, sysfs/device plumbing, hotplug, suspend/resume, and boot-param policy.
- Important symbols: `do_machine_check()`, `machine_check_poll()`, `mce_prep_record*()`, `mce_log()`, `mca_bsp_init()`, `mcheck_cpu_init()`, `mcheck_init()`, `mcheck_init_device()`, `mce_disable_bank()`, `mce_notify_irq()`, and global state like `mca_cfg`, `mce_flags`, `mce_poll_banks`, `mce_banks_ce_disabled`.
- Dependencies/config: depends on vendor hooks from `internal.h`, timer/workqueue/irq_work/notifier/syscore/cpuhp/debugfs infrastructure, CMCI/APEI support, memory failure support, TDX helper, and architecture-specific entry macros (`DEFINE_IDTENTRY_MCE`, `DEFINE_FREDENTRY_MCE`).
- Integration role: orchestrates all vendor backends and userspace surfaces. Vendors contribute feature init/clear, filtering, usability tests, storm handling, and severity quirks; userspace sees sysfs machinecheck devices, optional `/dev/mcelog`, and debugfs controls.
- Risks/study notes: #MC path runs with instrumentation mostly disabled and uses carefully limited external calls; broadcast rendezvous state (`mce_callin`, `mce_executing`, `global_nwo`) is subtle and timeout-driven; corrected-error flow is split between polling, CMCI, and firmware-first exclusion, so bank ownership/state is distributed across per-CPU bitmaps and vendor code.
