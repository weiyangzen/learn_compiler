# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps.c`
- Purpose: full Render Power States control path for dynamic GPU frequency management, including init, enable/disable, timer/interrupt based load tracking, wait-boosting, sysfs-style limit updates, debug dumping, and legacy IPS integration.
- Important symbols/configuration: `intel_rps_init/_early/enable/disable/park/unpark`, `intel_rps_set()`, `intel_rps_boost()`, `rps_work()`, `rps_timer()`, `gen5/gen6/gen8/gen9/chv/vlv_*` init/enable/set helpers, `gen6_rps_irq_handler()`, `gen11_rps_irq_handler()`. Constants `GT_FREQUENCY_MULTIPLIER` and `GEN9_FREQ_SCALER` are consumed via the header.
- Core model: frequencies are stored in platform-specific “hw units”; `intel_gpu_freq()` and `intel_freq_opcode()` convert to/from MHz. RPS can be driven by PM interrupts or by a software timer when engine busy-time stats are available.
- Load evaluation: `rps_timer()` aggregates per-engine busy deltas with weighted top-3 contribution; `rps_work()` consumes PM events and waiter boost state to compute `new_freq` using `last_adj`, soft limits, and platform quirks like CHV even bins.
- SLPC split: many APIs short-circuit to GuC SLPC when `intel_uc_uses_guc_slpc()` is true; otherwise they use legacy MMIO/PUnit programming. This dual path is visible in boost, min/max queries, and manual unslice raise/lower.
- Dependencies: GT/engine busy-time stats, uncore MMIO, runtime PM, GuC SLPC, Valleyview IOSF sideband, display RPS hooks, irq infrastructure, pcode access, and external `intel_ips` linkage for Ironlake.
- Integration role: this is the policy/mechanism layer connecting engine activity to frequency requests and exposing control/query helpers used by GT PM, display, waitboost, and debug interfaces.
- Risks: concurrency is split across `rps->lock`, `rps->power.mutex`, `gt->irq_lock`, timer/workqueue context, and `mchdev_lock` for IPS. A large amount of platform-specific register programming and WA logic means mistakes are generation-sensitive.
- Study notes: follow `intel_rps_init()` to understand capability discovery and default limits, `intel_rps_enable()` for platform enable flow, then `rps_work()` for the steady-state governor. The SLPC branches are a separate conceptual path from classic RPS.
