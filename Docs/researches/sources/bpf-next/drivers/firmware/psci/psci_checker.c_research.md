# Research: sources/bpf-next/drivers/firmware/psci/psci_checker.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/psci/psci_checker.c`
- Purpose: late-init self-test module for PSCI hotplug and cpuidle/suspend behavior.
- Important symbols: `psci_ops_check()`, `down_and_up_cpus()`, `hotplug_tests()`, `suspend_tests()`, worker `suspend_test_thread()`, completions `suspend_threads_started/done`.
- Dependencies/integration: consumes exported `psci_ops` and `psci_tos_resident_on()`, uses CPU hotplug (`remove_cpu`/`add_cpu`), cpuidle driver state tables, timers, and per-CPU kthreads pinned to online CPUs.
- Behavior: hotplug tests validate expected error codes for last CPU and TOS-resident CPU; suspend tests iterate cpuidle states `1..state_count-1` for `NUM_SUSPEND_CYCLE` rounds and classify full suspend vs shallower state vs error.
- Risks: assumes initcall-time exclusivity over hotplug/cpuidle activity; suspend tests only work where cpuidle exists and may be noisy on platforms with unusual timer-broadcast behavior; errors are aggregated but not deeply diagnosed.
- Study notes: this is validation code, not runtime control logic. Read it alongside `psci.c` to understand expected PSCI semantics from the kernel side.
