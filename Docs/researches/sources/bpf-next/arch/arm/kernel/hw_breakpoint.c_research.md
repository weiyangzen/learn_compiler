# Research: sources/bpf-next/arch/arm/kernel/hw_breakpoint.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/hw_breakpoint.c`
- Purpose: ARM32 hardware breakpoint/watchpoint backend for perf/ptrace, including register discovery, installation/removal, exception handling, single-step emulation, and CPU/PM reinitialization.
- Important symbols/config: per-CPU slot arrays `bp_on_reg`/`wp_on_reg`; global capabilities `core_num_brps`, `core_num_wrps`, `debug_arch`, `has_ossr`, `max_watchpoint_len`; register access helpers `read_wb_reg()`/`write_wb_reg()`; parse/install path `hw_breakpoint_arch_parse()`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`.
- Dependencies: perf (`struct perf_event`, `perf_bp_event`), ARM debug CP14 access macros, undef/fault hooks, CPU hotplug/PM, ptrace HW breakpoint consumers, CFI reporting when `CONFIG_CFI`.
- Integration role: exposes slot counts and max watchpoint size to generic HW-breakpoint code; routes debug exceptions to perf callbacks; reserves mismatch BRPs for watchpoint single-step; resets/reenables debug state on CPU online and CPU_PM exit.
- Risks: heavy architecture/version branching; pre-v7.1 watchpoints are intentionally limited to one usable slot; monitor mode or debug powerdown failure silently disables feature set; mismatch/single-step path is subtle and privilege-sensitive.
- Study notes: watchpoint attribution uses a distance heuristic, not exact decode, on some CPUs; initialization blacklists Scorpion and aggressively clears vector catch/debug registers to avoid stale debug state.
