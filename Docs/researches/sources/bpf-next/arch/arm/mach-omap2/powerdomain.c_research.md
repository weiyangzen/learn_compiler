# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomain.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomain.c`
Purpose: core powerdomain framework: registration, lookup, iteration, state programming, bookkeeping, context save/restore hooks, and low-power-state selection. Important symbols are the global `pwrdm_list`, `struct pwrdm_ops *arch_pwrdm`, public APIs like `pwrdm_register_platform_funcs()`, `pwrdm_set_next_pwrst()`, `omap_set_pwrdm_state()`, `pwrdm_get_valid_lp_state()`, and the transition accounting helpers that feed tracing/debug counters. Dependencies span clockdomain, voltagedomain, SoC detection, tracepoints, and arch-specific pwrdm ops implementations. Risks: this is central state machinery; misregistered ops or bad per-domain metadata can corrupt PM behavior globally, and the framework relies on the first associated clockdomain for some wake/sleep transitions.
