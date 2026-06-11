# Research: sources/bpf-next/arch/x86/kernel/cpu/umwait.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/umwait.c`
Implements system-wide control of `IA32_UMWAIT_CONTROL`, including sysfs exposure and CPU hotplug/suspend handling. Important symbols are cached MSR state (`umwait_control_cached`, `orig_umwait_control_cached`), the synchronized update path `umwait_update_control()`, hotplug callbacks, syscore resume hook, and sysfs attributes `enable_c02`/`max_time` grouped under `umwait_control`. Dependencies include `X86_FEATURE_WAITPKG`, MSR read/write helpers, `cpuhp_setup_state()`, `on_each_cpu()`, syscore registration, and the CPU subsystem’s root device for sysfs. Integration role is policy propagation for UMWAIT/C0.2 behavior across all CPUs; main risks are cross-CPU races during sysfs writes and hotplug, handled here via interrupt disabling and `umwait_lock`. Study note: `orig_umwait_control_cached` is intentionally immutable after init so offline CPUs restore firmware defaults cleanly.
