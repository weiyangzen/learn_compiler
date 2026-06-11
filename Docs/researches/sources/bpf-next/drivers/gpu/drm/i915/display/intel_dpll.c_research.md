# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll.c

Source group: `group-001659-8e3485372030`
Grouped report: `Docs/researches/groups/group-001659-8e3485372030_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll.c`
- Purpose: per-platform DPLL math, hardware-state readout, and legacy/non-shared PLL enable-disable logic. It computes divisors, derives `port_clock`/`dpll_hw_state`, and selects a platform-specific compute/get hook through `intel_dpll_init_clock_hook()`.
- Important symbols/configuration: `struct intel_limit` plus the many `intel_limits_*` tables define legal divider/VCO/dot ranges per generation/output type. `i9xx_calc_dpll_params()`, `vlv_calc_dpll_params()`, `chv_calc_dpll_params()` are the core formulas. `*_find_best_dpll()` functions search divider space. `i9xx_compute_dpll()`, `vlv_compute_dpll()`, `chv_compute_dpll()` populate hardware state, while `*_enable_pll()` and `*_disable_pll()` program hardware for pre-shared-DPLL platforms.
- Dependencies: display platform flags, panel SSC helpers, encoder-type predicates, DPIO sideband access for VLV/CHV, and the DPIO PHY mapping helpers declared in `intel_dpio_phy.h`.
- Integration role: this file is the clock-calculation backend for `intel_dpll_crtc_compute_clock()` / `intel_dpll_crtc_get_dpll()`. For older platforms it also performs actual PLL programming directly; for newer shared-DPLL platforms it mainly computes clock state and lets `intel_dpll_mgr.c` manage sharing/reservation.
- Risks: heavy platform branching, fixed-point fractional math (`m2 << 22` on CHV/BXT), and large brute-force searches make correctness sensitive to subtle limit-table or rounding mistakes. Comments explicitly flag some paths as messy, and there are many hardware magic values with limited local justification.
- Study notes: separate three concerns when reading: divisor math, CRTC hook selection, and hardware programming. BXT HDMI clock search is exposed here via `bxt_find_best_dpll()` but actual BXT shared-PLL management lives in `intel_dpll_mgr.c`.
