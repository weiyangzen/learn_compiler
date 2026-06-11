# Research: sources/bpf-next/drivers/clk/samsung/clk-cpu.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-cpu.c`
- Purpose: generic Samsung/Exynos CPU-clock implementation. It wraps a CPU-domain clock as a `clk_hw`, registers a notifier on the primary parent PLL, and coordinates safe parent switching plus divider programming around rate changes.
- Core data structures: `struct exynos_cpuclk_regs` abstracts register layout; `struct exynos_cpuclk_chip` binds layout-specific pre/post callbacks; `struct exynos_cpuclk` stores runtime state, alternate parent, base address, config table, notifier, flags, and chip descriptor.
- Main flow: `exynos_register_cpu_clock()` resolves `parent` and `alt_parent`, allocates `exynos_cpuclk`, registers `exynos_cpuclk_notifier_cb` on the parent, duplicates the config array, then registers a clock whose rate equals its parent rate. `samsung_clk_register_cpu()` is just the bulk wrapper.
- Layout-specific logic: Exynos4210/5433 callbacks switch to an alternate parent, apply safe divider values, wait for divider/mux stabilization, then switch back after the PLL rate change. Exynos850 differs because the cluster block lacks a CPU divider; it rate-limits the alternate path by changing the upstream `CPUCLx_SWITCH` divider and programs four per-output dividers directly.
- Dependencies/integration: relies on Linux CCF notifiers, Samsung clock-provider infrastructure, `struct samsung_cpu_clock` metadata from other SoC files, and explicit rate tables whose `prate` values are in KHz.
- High-risk bug visible here: `exynos_register_cpu_clock()` counts config entries until `prate == 0` but duplicates only the nonzero entries with `kmemdup_array()`. The pre/post callbacks later scan `cpuclk->cfg` until they either match or see a terminating `prate == 0`, so the copied array has no sentinel and can be read out of bounds if the requested rate is absent.
- Other risks: timeout helpers only log via `pr_err()` and do not fail hard after hardware stabilization timeouts; most correctness depends on exact config tables supplied by SoC files, especially `div0/div1` encoding and flag selection.
- Study notes: the interesting part is not clock registration but the transition choreography. Follow `PRE_RATE_CHANGE` and `POST_RATE_CHANGE` paths per layout to understand how safe switching is preserved.
