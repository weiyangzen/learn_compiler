# Research: sources/bpf-next/tools/testing/selftests/cpufreq/cpu.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpufreq/cpu.sh`
Purpose: low-level CPU iteration and hotplug helpers for the cpufreq shell suite. Important symbols: `for_each_cpu`, `for_each_non_boot_cpu`, `offline_cpu`, `online_cpu`, `reboot_cpu`, `reboot_cpus`, `print_unmanaged_cpus`, and `count_cpufreq_managed_cpus`. Dependencies: sourced `cpufreq.sh` for shared globals like `CPUROOT`; sysfs CPU directories. Integration role: shared substrate for cpufreq tests that need CPU enumeration or hotplug cycling. Risks: circular sourcing is handled only by guard variables; loops use `ls | grep` parsing and unquoted expansions; helper functions assume `CPUROOT` already set by `main.sh`. Study notes: “reboot” here means offline/online of CPU sysfs state, not machine reboot.
