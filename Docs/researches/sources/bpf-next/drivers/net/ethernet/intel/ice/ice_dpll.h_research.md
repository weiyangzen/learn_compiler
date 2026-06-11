# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.h

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.h`
- Purpose: declares the DPLL-side data model shared by the ICE driver and conditionally exposes `ice_dpll_init()` / `ice_dpll_deinit()`.
- Important symbols/config:
  - `enum ice_dpll_pin_sw` defines the two software-controlled connector slots.
  - `struct ice_dpll_pin` stores the Linux `dpll_pin`, ICE-local indices/state, parent relationships, cached frequency/phase data, SW routing links (`input`/`output`), and notifier/fwnode state.
  - `struct ice_dpll` stores one DPLL device’s cached state, active input tracking, priority table, and registered ops.
  - `struct ice_dplls` is the PF-wide container: worker state, arrays of input/output pins, SW pins, recovered-clock pin, counters, phase limits, and feature flags.
  - `CONFIG_PTP_1588_CLOCK` gates the whole feature; stubs become no-ops when disabled.
- Dependencies: includes `ice.h`; relies on Linux `dpll`, workqueue, mutex, completion, and firmware-node types through transitive headers.
- Integration role: provides the in-memory contract that `ice_dpll.c` populates and the PF embeds.
- Risks:
  - The register/mask macros after the header guard (`ICE_CGU_R10`, `ICE_CGU_R11`, etc.) are outside `#ifndef _ICE_DPLL_H_`; they still work but leak beyond the guard and are unusual enough to deserve scrutiny.
  - `ICE_DPLL_RCLK_NUM_MAX` hard-caps parent arrays at 4, so callers must respect firmware/hardware limits.
- Study notes: map fields here directly to the update paths in `ice_dpll.c`; most of the file is schema, not behavior.
