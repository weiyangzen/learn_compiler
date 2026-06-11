# Research: sources/bpf-next/tools/testing/selftests/cpufreq/cpufreq.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpufreq/cpufreq.sh`
Purpose: cpufreq-specific helpers for reading sysfs, replaying writable values, switching frequencies, and driving basic sanity sequences. Important symbols: `for_each_policy`, `read_cpufreq_files_in_dir()`, `update_cpufreq_files_in_dir()`, `find_current_freq()`, `set_cpu_frequency()`, `test_all_frequencies()`, `shuffle_frequency_for_all_cpus()`, `cpufreq_basic_tests()`, and `do_suspend()`. Dependencies: sourced `cpu.sh`, `CPUROOT/CPUFREQROOT/SYSFS` globals, sysfs cpufreq layout, and optionally `rtcwake`. Integration role: central behavior library for `main.sh`; most higher-level tests call into this file. Risks: recursive directory walkers parse `ls` output and permissions text; writing back existing values to all writable files may still trigger side effects; suspend tests depend on platform power-state support. Study notes: `apply_interval_us=0` style “default” logic is elsewhere; here the suite mostly treats sysfs as black-box control surface and reuses current values to probe writeability.
