# Research: sources/bpf-next/tools/power/cpupower/utils/cpupower.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpupower.c`
Main entry point for the cpupower CLI. It owns global process state (`cpupower_cpu_info`, `run_as_root`, `base_cpu`, `cpus_chosen`, `online_cpus`, `offline_cpus`), command registration, global option stripping (`-c`, `-h`, `-v`, debug), version/help output, and root/MSR setup. Dependencies span every subcommand plus bitmask/cpuinfo helpers. Integration role is central orchestration: discover CPUs, detect x86 capabilities, enforce root requirements, then dispatch. Risks: cleanup only happens on matched-command paths, `modprobe msr` is invoked through `system()`, and global mutable state makes behavior cross-file rather than purely local.
