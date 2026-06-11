# Research: sources/bpf-next/tools/power/cpupower/bench/system.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/system.c`
Purpose: runtime/system helper layer for benchmark timing, governor switching, CPU affinity, and scheduling priority.

Important symbols/configuration: `get_time()` returns epoch microseconds; `set_cpufreq_governor()` relies on libcpupower; `set_cpu_affinity()` and `set_process_priority()` adjust the benchmark process; `prepare_user()` estimates run duration; `prepare_system()` applies affinity/priority from config.

Dependencies: sched APIs, `cpufreq.h`, `cpupower.h`, and benchmark config headers.

Integration role: isolates system interaction from the core benchmark loop.

Risks/study notes: priority changes use `SCHED_OTHER`, so “high/low” may not mean real RT priority; duration estimate includes a suspicious extra `config->load + ... * 4` term and is only approximate.
