# Research: sources/bpf-next/tools/testing/selftests/resctrl/resctrl_val.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl_val.c`
Purpose: shared measurement/execution engine for MBM/MBA/CMT-style tests, including IMC perf discovery, bandwidth collection, benchmark child management, and signal cleanup.

Important symbols/configuration: IMC discovery is based on `DYN_PMU_PATH`, `UNCORE_IMC`, and `events/cas_count_read`; `SCALE` converts raw counts. `resctrl_val()` is the main driver: pin parent, assign PID to resctrl, optionally prepare `fill_buf`, fork benchmark, loop `setup()`/`measure()`, then kill the child.

Dependencies/integration: consumed by MBM/MBA/CMT and linked with `resctrlfs.c` and `fill_buf.c`. Also owns global signal-path state `bm_pid` and `current_test`.

Risks: `ctrlc_handler()` exits `EXIT_SUCCESS` after cleanup even on interruption, which can hide failure context. The benchmark child is always killed with `SIGKILL`; there is no graceful shutdown or wait, so cleanup semantics rely on kernel process teardown.

Study notes: IMC enumeration parses sysfs dynamically rather than hardcoding PMU ids, which makes the code portable across IMC counts but tightly coupled to sysfs naming.
