# Research: sources/bpf-next/drivers/gpu/drm/radeon/cypress_dpm.c

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cypress_dpm.c`
Purpose: Cypress/Evergreen dynamic power management implementation. It translates BIOS/power-table data into SMC firmware tables, programs clocks/voltages/memory timings, manages PCIe Gen2 behavior, and orchestrates runtime power-state transitions.

Important symbols/configuration:
- Key constants: `SMC_RAM_END`, `MC_CG_ARB_FREQ_F0..F3`, `MC_CG_SEQ_DRAMCONF_S0/S1`, `MC_CG_SEQ_YCLK_SUSPEND/RESUME`.
- Major flows:
  - PCIe/link management: `cypress_enable_dynamic_pcie_gen2`, `cypress_advertise_gen2_capability`, link-speed notify helpers.
  - Clock/power gating: `cypress_gfx_clock_gating_enable`, `cypress_mg_clock_gating_enable`, `cypress_enable_spread_spectrum`.
  - SMC table construction: `cypress_convert_power_level_to_smc`, `cypress_convert_power_state_to_smc`, `cypress_populate_smc_initial_state`, `cypress_populate_smc_acpi_state`, `cypress_init_smc_table`.
  - Memory timing/MC table handling: `cypress_initialize_mc_reg_table`, `cypress_populate_mc_reg_table`, `cypress_force_mc_use_s0/s1`, `cypress_program_memory_timing_parameters`.
  - Lifecycle: `cypress_dpm_init`, `cypress_dpm_enable`, `cypress_dpm_set_power_state`, `cypress_dpm_disable`, `cypress_dpm_fini`.

Dependencies:
- Hardware/BIOs helpers from `atom.h`, `rv770.h`, `r600_dpm.h`, `evergreen.h`, `evergreend.h`, `radeon_asic.h`.
- Optional ACPI hooks behind `CONFIG_ACPI`.
- Extensive reliance on Radeon register macros and SMC structs; SMC payloads are written in big-endian form via `cpu_to_be16/32`.

Integration role:
- This is the Cypress backend for the Radeon DPM framework, using `rdev->pm.dpm.priv` as `struct evergreen_power_info`.
- It bridges three worlds: AtomBIOS tables, live hardware registers, and SMC SRAM-resident firmware state tables.
- Runtime switching uploads a new software state and, when enabled, a matching MC register table, then asks the SMC to apply it.

Risks:
- Sequencing is hardware-sensitive and partially stateful; failures after some register writes can leave the GPU mid-transition.
- Polling loops (`usec_timeout`, `udelay`) assume responsive hardware and have limited recovery logic.
- `cypress_populate_voltage_value()` fails if a requested voltage exceeds every table entry; callers depend on BIOS tables being well-formed.
- `cypress_wait_for_mc_sequencer()` and `cypress_force_mc_use_s0/s1()` manipulate DRAM sequencing directly; mistakes here are high-impact.
- `cypress_dpm_init()` sets `pi->ref_div` in a way that looks inverted:
  - on `radeon_atom_get_clock_dividers()` failure it uses `dividers.ref_div + 1`
  - on success it falls back to `R600_REFERENCEDIVIDER_DFLT`
  This is worth verifying against surrounding drivers.

Study notes:
- Data path to learn first: Atom power tables -> `rv7xx_ps`/`rv7xx_pl` -> `RV770_SMC_*` structs -> `rv770_copy_bytes_to_smc()`.
- GDDR5 handling adds strobe mode, DLL decisions, and EDC flags; non-GDDR5 takes a simpler path.
- Dynamic AC timing compresses only varying MC registers using `valid_flag`, then uploads per-power-level timing blocks.
- PCIe speed requests are asymmetric by design: request increases before a state change, decreases after.
