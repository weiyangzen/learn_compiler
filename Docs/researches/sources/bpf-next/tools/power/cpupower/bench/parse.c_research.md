# Research: sources/bpf-next/tools/power/cpupower/bench/parse.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/parse.c`
Purpose: config parsing and logfile preparation for `cpufreq-bench`.

Important symbols/configuration: `string_to_prio()` maps textual priorities; `prepare_output()` ensures the directory exists and creates a timestamped logfile, optionally including uname node/release; `prepare_default_config()` seeds defaults and optionally loads `DEFAULT_CONFIG_FILE`; `prepare_config()` parses `key = value` lines.

Dependencies: stdio/stdlib, `uname`, `mkdir`, directory APIs, `parse.h`, `config.h`.

Integration role: common setup layer shared by the benchmark main program.

Risks/study notes: `prepare_output()` calls `closedir(dir)` even when `opendir()` failed and `dir` is `NULL`; config-file parse on failure frees the passed `config`, which is surprising ownership behavior; setting `output` from config opens a new file without closing a prior non-stdout handle.
