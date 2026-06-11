# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.c

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.c`
- Purpose: top-level orchestrator for Intel uC features on a GT: default policy selection, firmware fetch/init/fini, hardware bring-up, communication enable/disable, reset/suspend/resume handling, and feature composition across GuC, HuC, and GSC uC.
- Key configuration: `uc_expand_default_options()` derives default `enable_guc` policy by platform; `__confirm_options()` logs and validates requested modes. WOPCM programming in `uc_init_wopcm()` is a hard prerequisite for GuC/HuC load.
- Important symbols: `intel_uc_init_early()` chooses `uc_ops_on` vs `uc_ops_off`; `__uc_init_hw()` is the main load path: WOPCM init, GuC reset, HuC upload, ADS/params, GuC upload, CT comms enable, HuC auth/update, GuC submission enable, optional SLPC enable; `intel_uc_reset_prepare/reset/reset_finish()` delegate reset handling into GuC submission and uC sanitization.
- Dependencies: directly coordinates GuC CT, GuC submission, SLPC, ADS, GSC uC, HuC auth, RPS frequency/power limit helpers, runtime PM, IRQ handling, and firmware fetch/mapping helpers.
- Integration role: central state machine for the entire `gt/uc` subsystem. Other files expose feature-specific pieces; this file decides when they run and in which order.
- Risks: order-of-operations is critical. Examples visible here: HuC must upload before GuC; communication must be enabled before processing deferred MMIO messages; runtime suspend waits for outstanding submission G2H before CT teardown; reset path sanitizes both uC state and submission state. Error handling intentionally keeps KMS alive while disabling advanced uC features.
- Study notes: start with `uc_expand_default_options()`, then `__uc_init()`, then `__uc_init_hw()`. After that, study `guc_enable_communication()`/`guc_disable_communication()` and reset/suspend paths; those define the subsystem’s lifecycle boundaries.
