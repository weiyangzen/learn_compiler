# Research: sources/bpf-next/kernel/panic.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/panic.c`
- Purpose: kernel panic, oops, warning, taint, and panic-policy implementation, including crash dump ordering and panic-time CPU coordination.
- Important symbols: `vpanic()`, `panic()`, `panic_try_start()`, `panic_in_progress()`, `nmi_panic()`, `check_panic_on_warn()`, `add_taint()`, `print_tainted[_verbose]()`, `panic_notifier_list`.
- Configuration and interfaces: sysctls for `panic`, `panic_on_oops`, `panic_print`/`panic_sys_info`, `panic_on_warn`, `warn_limit`, plus sysfs `warn_count`; boot params include `panic_force_cpu`, `oops=panic`, `panic_on_taint`, `panic_sys_info=...`.
- Dependencies: kmsg dump, kgdb, kexec/crash dump, console flush/replay, notifier chains, sysctl/sysfs, debugfs `clear_warn_once`, backtrace helpers, arch overrides for stop/shutdown behavior.
- Integration role: this is the top-level fatal error path, ordering console escalation, stack dump, CPU shutdown, notifier execution, sys-info dumping, optional crash kernel handoff, and timed reboot.
- Risks and study notes: panic redirection to a forced CPU is crash-dump specific and guarded by `panic_redirect_cpu`; repeated WARN in panic path is explicitly defused. The file also owns taint semantics, so policy changes here affect lockdown and admin observability.
