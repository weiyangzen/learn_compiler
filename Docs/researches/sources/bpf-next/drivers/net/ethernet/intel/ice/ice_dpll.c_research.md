# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.c

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.c`
- Purpose: implements ICE driver integration with the Linux `dpll` subsystem for clock/DPLL control, exposing EEC/PPS devices plus input, output, recovered-clock, and software-muxed SMA/U.FL pins.
- Important symbols/config:
  - `enum ice_dpll_pin_type` splits direct inputs/outputs, recovered clocks, and software wrapper pins.
  - Callback families such as `ice_dpll_input_ops`, `ice_dpll_output_ops`, `ice_dpll_pin_sma_ops`, `ice_dpll_pin_ufl_ops`, `ice_dpll_rclk_ops`, `ice_dpll_ops`, `ice_dpll_pom_ops`.
  - Device-specific constants/macros encode pin numbering, TLV parsing, esync defaults, periodic monitor cadence, and E810/E825 quirks.
  - `ice_dpll_periodic_work()` polls hardware state, phase offsets, and emits `dpll_*_change_ntf()` notifications.
- Dependencies: heavy use of ICE adminq/CGU helpers (`ice_aq_*`, `ice_get_cgu_state`, `ice_read_sma_ctrl`, `ice_tspll_cfg_*`), Linux `dpll` core/netlink APIs, `fwnode` lookup/notifier support, and kernel workqueue/kthread infrastructure.
- Integration role:
  - Translates netlink-facing `dpll` operations into CGU register/adminq operations.
  - Maintains cached SW state (`freq`, `flags`, `phase_adjust`, `phase_offset`, active input, priorities) under `pf->dplls.lock`.
  - Handles two hardware families differently: E810 uses on-device CGU pin registration; E825 recovered clocks can depend on firmware-described parent pins and asynchronous notifier registration.
- Risks:
  - Complex state caching: many getters return cached fields and rely on prior `ice_dpll_pin_state_update()` refreshes.
  - Software pin routing is coupled: changing SMA/U.FL direction/state can silently affect the paired connector, hence explicit peer notifications.
  - Init/deinit/error paths are large and highly branched; leaks or stale registrations are easy failure points.
  - Generic fallback (`pf->dplls.generic`) changes pin semantics if firmware-reported counts do not match known layouts.
  - Periodic polling disables itself after repeated acquisition failures (`ICE_CGU_STATE_ACQ_ERR_THRESHOLD`), so recovery depends on higher-level reinit/reset.
- Study notes: read in this order: init paths (`ice_dpll_init_*`), pin-info builders (`ice_dpll_init_info_*`), DPLL/pin ops tables, then periodic update/notification flow. The reference-sync TLV parsing and SW-pin mux handling are the most hardware-specific parts.
