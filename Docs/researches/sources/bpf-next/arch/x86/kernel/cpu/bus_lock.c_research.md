# Research: sources/bpf-next/arch/x86/kernel/cpu/bus_lock.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/bus_lock.c`
- Purpose: implements split-lock and bus-lock detection policy, including boot parsing, MSR programming, warning/fatal/ratelimit behaviors, guest handling, and mitigation throttling.
- Important symbols: `enum split_lock_detect_state`, global `sld_state`, `msr_test_ctrl_cache`, `cpu_model_supports_sld`, `bld_ratelimit`, `sysctl_sld_mitigate`, and `buslock_sem`.
- Configuration: boot option `split_lock_detect=` accepts `off`, `warn`, `fatal`, or `ratelimit:<n>`. `CONFIG_PROC_SYSCTL` adds `/proc/sys/kernel/split_lock_mitigate` to enable the “misery factor” throttling path.
- Dependencies: uses `MSR_TEST_CTRL` and `MSR_IA32_DEBUGCTLMSR`, CPU feature bits `X86_FEATURE_SPLIT_LOCK_DETECT` / `X86_FEATURE_BUS_LOCK_DETECT`, cpuhotplug, delayed work, and KVM export `handle_guest_split_lock()`.
- Integration role: `sld_setup()` is the init entry point. `split_lock_init()` and `bus_lock_init()` then program hardware behavior based on chosen mode; trap handlers call `handle_user_split_lock()` and `handle_bus_lock()`.
- Runtime behavior: warn mode temporarily disables split-lock detection per CPU so progress can continue, then reenables it via delayed work. With mitigation enabled it also injects a 10ms sleep and serializes offenders with `buslock_sem`.
- Risks: per-core `MSR_TEST_CTRL` is treated as effectively per-CPU, and comments explicitly note races between siblings. CPU offline handling exists because delayed reenabling can migrate and otherwise leave sibling state inconsistent on HT systems.
- Study notes: distinguish `#AC` split-lock handling from `#DB` bus-lock handling. The code is as much about policy throttling and hotplug repair as about raw MSR enablement.
