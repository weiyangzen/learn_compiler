# Research: sources/binutils-gdb/gprofng/src/collctrl.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/collctrl.cc`
- Purpose: implements `Coll_Ctrl`, the main collection-configuration/state machine for experiment naming, profiling modes, hardware counters, Java settings, group files, experiment directories, and GUI/CLI control serialization.
- Important symbols/config: constructors initialize host/CPU/timer defaults; `check_consistency()` enforces incompatible option combinations; setters (`set_clkprof`, `set_hwcstring`, `set_synctrace`, `set_heaptrace`, `set_count`, `set_java_mode`, etc.) mutate individual controls; `build_data_desc()` serializes the active collector configuration; `join_group()` manages `.erg` files with `fcntl` locking; `update_expt_name()` and related helpers manage `.er` naming/versioning.
- Dependencies/integration: depends on `hwcdrv`, `StringBuilder`, filesystem/process APIs, regex, signals, `/proc/cpuinfo`, and numerous utility helpers; this is the operational control plane that feeds the collector and the GUI IPC layer.
- Risks/study notes: state management is highly manual and rollback is partial in some setters; `set_java_args()` does not reset `njava_args` before recounting, so repeated calls can accumulate stale counts; `set_default_stem()` overwrites `default_stem` without freeing the old value; `update_expt_name()` mutates `readdir()` entry buffers while scanning; `remove_exp_dir()` only calls `rmdir`, so cleanup assumes an empty experiment directory.
