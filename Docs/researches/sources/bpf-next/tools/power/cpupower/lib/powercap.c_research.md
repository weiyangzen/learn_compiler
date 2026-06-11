# Research: sources/bpf-next/tools/power/cpupower/lib/powercap.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/powercap.c`
Purpose: libcpupower implementation for Intel RAPL powercap sysfs discovery and zone traversal.

Important symbols/configuration: reads top-level enable state and hardcodes driver identity as `intel-rapl`; `sysfs_powercap_get64_val()` reads `power_uw`, `energy_uj`, and max ranges; `powercap_read_zone()` recursively walks child directories named `intel-rapl:*`, filling a `powercap_zone` tree; `powercap_init_zones()` seeds the root at `intel-rapl/intel-rapl:0`; `powercap_walk_zones()` applies a callback recursively.

Dependencies: `powercap.h` plus dirent/stat/sysfs helpers implemented locally.

Integration role: provides tree-structured access to the kernel powercap/RAPL sysfs ABI for cpupower reporting.

Risks/study notes: implementation is explicitly hardcoded for Intel RAPL and not generic powercap; some path handling uses `strcat` on fixed buffers and depends on conservative path sizes; child discovery mixes `stat()` and `fstatat()` oddly; setter functions are stubs returning success-like values without doing work.
