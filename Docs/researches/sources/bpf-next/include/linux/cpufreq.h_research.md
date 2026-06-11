# Research: sources/bpf-next/include/linux/cpufreq.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpufreq.h`
Core cpufreq API header: `struct cpufreq_policy`, `cpufreq_driver`, governors, notifier API, frequency-table helpers, QoS constraints, fast-switch paths, sysfs attributes, and OF perf-domain helpers. It integrates scheduler, thermal, PM QoS, OPP/EM, hotplug, and sysfs; high-value study areas are the policy lock rules (`rwsem`/guards), sorted vs unsorted table search logic, fast-switch contracts, and config-driven stubs that radically change available behavior.
