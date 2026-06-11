# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_wl.c

Source group: `group-001656-b56168827c29`
Grouped report: `Docs/researches/groups/group-001656-b56168827c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_wl.c`
- Purpose: implements DMC wakelock support for platforms where software must explicitly force exit from deep display DC states before touching powered-down registers.
- Important symbols/configuration: `ENABLE_DMC_WL_*` parameter modes control behavior; `DMC_WAKELOCK_CTL_TIMEOUT_US` and `DMC_WAKELOCK_HOLD_TIME` tune lock acquisition and delayed release. Hardcoded register-range tables (`powered_off_ranges`, `xe3lpd_dc5_dc6_dmc_ranges`, `xe3lpd_dc3co_dmc_ranges`) define when a given MMIO access should take the wakelock.
- Dependencies: uses `struct intel_dmc_wl` from the companion header, `intel_de_*_fw` MMIO helpers, DMC wakelock register definitions from `intel_dmc_regs.h`, display params/platform helpers, workqueues, spinlocks, and refcount APIs.
- Integration role: this is an MMIO-access guard. `intel_dmc_wl_enable()` turns the hardware mechanism on when dynamic DC states are enabled; `intel_dmc_wl_get()`/`put()` bracket register access and only assert the hardware lock when the target register falls into relevant powered-off/DMC-touched ranges.
- Concurrency model: state is protected by `wl->lock`; refcount tracks logical users; a delayed work item releases the hardware lock after a hold period to reduce repeated DC-exit churn. `__intel_dmc_wl_take()`/`release()` use atomic wait helpers because some callers can be in atomic context.
- Risks: register coverage is explicitly table-driven and currently Xe3LPD-centric, so missing ranges would silently skip required wake assertions. The file itself documents a possible race around re-enabling wakelock and then performing MMIO before hardware lock assertion. The “always locked” mode seeds refcount at 1 and changes normal lifetime assumptions.
- Study notes: the critical path is `intel_dmc_wl_get()` -> range check -> refcount transition -> `__intel_dmc_wl_take()`, and the symmetric delayed-release path in `intel_dmc_wl_put()` -> `__intel_dmc_wl_release()` -> `intel_dmc_wl_work()`.
