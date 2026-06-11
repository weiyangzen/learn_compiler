# Research: sources/bpf-next/drivers/gpu/drm/radeon/cypress_dpm.h

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cypress_dpm.h`
Purpose: private Cypress/Evergreen DPM header defining backend state, MC timing table structures, constants, and exported helper prototypes.

Important symbols/configuration:
- `struct evergreen_mc_reg_entry` and `struct evergreen_mc_reg_table`: hold memory-clock keyed AC timing snapshots plus packed register-address metadata.
- `struct evergreen_power_info`: Evergreen-specific extension of `struct rv7xx_power_info`; it must embed `rv7xx` first.
- Flags include `vddci_control`, `dynamic_ac_timing`, `mcls`, `light_sleep`, `memory_transition`, `pcie_performance_request`, `dll_default_on`, `uvd_enabled`.
- Defaults/macros: `CYPRESS_HASI_DFLT`, MGCG defaults, `CYPRESS_VRC_DFLT`, and PCIe performance request codes.

Dependencies:
- Includes `rv770_dpm.h` and `evergreen_smc.h` for base power structs and SMC table layouts/constants.

Integration role:
- Defines the shared state contract used by `cypress_dpm.c` and any adjacent Radeon DPM code.
- Separates Evergreen-specific policy/state from the generic RV770-era DPM machinery.

Risks:
- The “must be first” requirement on `rv7xx` is structural ABI inside the driver; reordering would break casts/helper accessors.
- `valid_flag` is a compact bitmap controlling which MC registers are material; any mismatch with table population logic corrupts packing.
- The header exposes many mutable capability flags; incorrect initialization changes power-management behavior globally.

Study notes:
- Read this before `cypress_dpm.c`; it names the persistent state that the `.c` file mutates.
- `current_rps/current_ps` and `requested_rps/requested_ps` mirror runtime state in a Cypress-specific cache, separate from generic DPM bookkeeping.
