# Research: sources/binutils-gdb/sim/common/sim-profile.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-profile.c`
- Purpose: default profiling subsystem covering instruction counts, memory/core accesses, model timing, PC sampling, output formatting, and CLI options.
- Important symbols: `profile_options`, `set_profile_option_mask`, `sim_profile_set_option`, `profile_option_handler`, `sim_install_profile`, `profile_info`, plus many feature-gated helpers like `profile_pc_init`, `profile_print_insn`, `profile_print_model`.
- Dependencies: options/module framework, event scheduler for PC sampling, simulator/profile macros from `sim-profile.h`, optional address-range helpers, host file I/O.
- Integration role: installs profiling state into every CPU, turns CLI flags into `PROFILE_DATA` configuration, collects runtime counters via macros elsewhere, and prints summary reports.
- Risks: feature set depends on many compile-time macros; some argument parsing is loose (`atoi`, minimal validation); `gmon.out` generation assumes host-native profile data layout except for target-endian header/sample conversion.
- Study notes: best read with `sim-profile.h`; this file is mostly policy/reporting over counters collected inline in the execution/core layers.
