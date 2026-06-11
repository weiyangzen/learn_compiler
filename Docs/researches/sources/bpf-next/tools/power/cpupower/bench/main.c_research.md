# Research: sources/bpf-next/tools/power/cpupower/bench/main.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/main.c`
Purpose: CLI frontend for `cpufreq-bench`.

Important symbols/configuration: long/short options map to output path, initial timings, step sizes, CPU, governor, priority, config file, cycles, rounds, verbosity; it builds a default config, optionally overlays config file and CLI values, prepares system state, then runs the benchmark.

Dependencies: `parse.h`/`system.h`/`benchmark.h`, `getopt_long`, and the benchmark/runtime helpers.

Integration role: entrypoint binding config parsing, privilege-sensitive setup, and measurement execution.

Risks/study notes: parse order means later CLI options override defaults and config-file values only if supplied after `-f`; `strncpy(config->governor, optarg, 14)` in the CLI path lacks explicit NUL termination unlike config-file parsing.
