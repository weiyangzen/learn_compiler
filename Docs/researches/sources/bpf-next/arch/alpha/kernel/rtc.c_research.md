# Research: sources/bpf-next/arch/alpha/kernel/rtc.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/rtc.c`
Purpose: Alpha RTC support built around CMOS/MC146818, with configurable or auto-detected non-1900 epochs and optional boot-CPU-only access.
Important symbols: `rtc_epoch`, `specifiy_epoch`, `init_rtc_epoch`, `alpha_rtc_read_time`, `alpha_rtc_set_time`, `alpha_rtc_ioctl`, `alpha_rtc_init`; `remote_*` wrappers exist for SMP platforms with `rtc_boot_cpu_only`.
Dependencies/integration: uses `mc146818_get_time/set_time`, registers a `rtc-alpha` platform device plus `rtc_class_ops`, and optionally marshals operations to `boot_cpuid` via `smp_call_function_single`.
Risks/study notes: epoch handling is the main Alpha-specific behavior here; remote RTC mode exists because some platforms require CMOS access only from the boot CPU; the command-line parser function is misspelled `specifiy_epoch` but wired correctly via `__setup`.
