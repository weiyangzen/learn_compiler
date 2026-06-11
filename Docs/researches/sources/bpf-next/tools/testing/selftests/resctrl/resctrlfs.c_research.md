# Research: sources/bpf-next/tools/testing/selftests/resctrl/resctrlfs.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrlfs.c`
Purpose: low-level resctrl filesystem and topology helper layer. It mounts/unmounts resctrl, discovers cache/domain properties, manages groups/tasks/schemata, exposes feature checks, and filters relevant dmesg output.

Important symbols/configuration: `RESCTRL_PATH`, `INFO_PATH`, `PHYS_ID_PATH`, plus helpers like `mount_resctrlfs()`, `get_domain_id()`, `get_cache_size()`, `write_bm_pid_to_resctrl()`, and `write_schemata()`. `snc_nodes_per_l3_cache()` and `snc_kernel_support()` encode SNC-specific topology handling.

Dependencies/integration: this is the core support library for all resctrl tests. It also exposes `perf_event_open()` syscall wrapping and generic `fgrep()`/`count_bits()` utilities.

Risks: some string handling uses fixed buffers and `sprintf`/`strncpy`, so paths are bounded but stylistically old. `cpus_offline_empty()` treats an empty read specially and otherwise returns false on parse errors, making SNC detection conservative.

Study notes: the file mixes filesystem operations with topology logic and signal-adjacent helpers, so it is the main “platform glue” unit of the suite.
