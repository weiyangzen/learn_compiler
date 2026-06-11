# Research: sources/bpf-next/drivers/gpu/drm/radeon/btc_dpm.c

Source group: `group-001773-ff22fb2242d9`
Grouped report: `Docs/researches/groups/group-001773-ff22fb2242d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/btc_dpm.c`

Purpose: Southern Islands-era Radeon DPM support for the Barts/Turks/Caicos family subset handled by the legacy `radeon` driver. The file mixes static hardware programming tables with runtime policy code for clocks, voltages, ULV, PCIe Gen2 switching, SMC state-table setup, memory-controller timing, and state transitions.

Important symbols/configuration:
- Large `static const u32` triplet tables (`*_cgcg_cgls_*`, `*_mgcg_*`, `*_sysls_*`) encode register/value/mask sequences for clock gating and light-sleep defaults, enable, and disable paths per ASIC family.
- `btc_valid_sclk[40]` defines the allowed core clock ladder used by `btc_find_valid_clock()` and the `btc_get_valid_{sclk,mclk}()` wrappers.
- `btc_blacklist_clocks[]` blocks specific `(sclk,mclk)` pairs and currently only supports the `RADEON_SCLK_UP` mitigation path.
- State/voltage helpers: `btc_apply_state_adjust_rules()`, `btc_adjust_clock_combinations()`, `btc_apply_voltage_dependency_rules()`, `btc_apply_voltage_delta_rules()`.
- SMC integration: `btc_init_smc_table()`, `btc_populate_ulv_state()`, `btc_dpm_enable()/disable()`, `btc_dpm_set_power_state()`.
- MC timing setup: `btc_initialize_mc_reg_table()`, `btc_set_mc_special_registers()`, `btc_set_ulv_dram_timing()`.

Dependencies:
- Heavy coupling to other Radeon power-management code: `rv770_*`, `cypress_*`, `r600_*`, `evergreen_*`, `radeon_atom_*`.
- Uses register access macros and constants from `btcd.h`, `radeon.h`, `rv770.h`, `evergreen.h`, and Linux kernel utilities/macros.
- External firmware/microcode interaction via `ni_mc_load_microcode()`, SMC message helpers, and AtomBIOS table parsing.

Integration role:
- Acts as the BTC-family specialization layer on top of shared RV770/Cypress DPM infrastructure.
- Converts parsed power tables and platform caps into SMC tables and runtime policy limits.
- Owns the sequencing around enable/disable and state switches: halt SMC, upload state/timings, resume SMC, optionally enable ULV, then track requested/current power states for debugfs and queries.

Risks:
- `btc_valid_sclk` contains `11500` between `110000` and `120000`; in-context this looks like a data anomaly that would distort valid-clock rounding.
- `btc_apply_voltage_dependency_rules()` ends with `max(*voltage, max_voltage)` semantics, which is unusual for a `max_voltage` ceiling and may over-raise voltage when the clock exceeds all dependency entries.
- `btc_dpm_init()` sets `pi->ref_div` from `dividers` when `radeon_atom_get_clock_dividers()` returns nonzero and uses the default on success; that branch direction looks suspicious.
- `btc_dpm_set_power_state()` stores `ret = btc_disable_ulv(rdev);` but never checks it before overwriting `ret`.
- Most hardware programming is opaque raw register tables; correctness depends on family selection and exact sequencing, making review and regression detection difficult.

Study notes:
- Read this file in layers: static register tables first, then policy helpers, then SMC/MC-table builders, then the public lifecycle (`init/setup/enable/pre_set/set/post_set/disable/fini`).
- `btc_program_mgcg_hw_sequence()` is the common executor for the triplet tables; understanding it makes the large constant blocks easier to classify.
- ULV support is conditional and tightly tied to matching a candidate power state against `eg_pi->ulv.pl`.
- Dynamic AC timing support is built from AtomBIOS MC register tables, then postprocessed to add LP/special command registers and validity bitmaps.
