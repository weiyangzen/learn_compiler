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

## `sources/bpf-next/drivers/gpu/drm/radeon/btc_dpm.h`

Purpose: Public header for the BTC-family DPM implementation. It exposes default constants and the cross-file helper/API surface used by the rest of the Radeon driver.

Important symbols/configuration:
- Default tuning constants: `BTC_RLP_UVD_DFLT`, `BTC_RMP_UVD_DFLT`, `BTC_LHP_UVD_DFLT`, `BTC_LMP_UVD_DFLT`.
- Family-specific MGCG defaults: `BARTS_MGCGCGTSSMCTRL_DFLT`, `TURKS_MGCGCGTSSMCTRL_DFLT`, `CAICOS_MGCGCGTSSMCTRL_DFLT`.
- ULV register defaults: `BTC_CGULVPARAMETER_DFLT`, `BTC_CGULVCONTROL_DFLT`.
- Exposes `extern u32 btc_valid_sclk[40];`.
- Declares helpers for arb register capture, hardware-sequence programming, blacklist skipping, clock/voltage rule application, DPM state queries, reset, and UVD notification.

Dependencies:
- Includes `radeon.h` and `rv770_dpm.h`, so the API is defined directly in terms of core Radeon DPM structs like `radeon_device`, `radeon_ps`, `rv7xx_pl`, and `radeon_clock_voltage_dependency_table`.

Integration role:
- Bridges generic Radeon DPM code and the BTC-specific implementation in `btc_dpm.c`.
- Centralizes family defaults that are also consumed when constructing SMC state and gating behavior.

Risks:
- The header exports `btc_valid_sclk` as mutable global state rather than `const`, which makes accidental runtime modification possible.
- It exposes helper-level entry points rather than a narrow lifecycle API, so callers can couple to implementation details.

Study notes:
- Useful as a quick index to the externally relevant pieces of `btc_dpm.c`.
- The constants here help decode magic values written into ULV and MGCG-related registers in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/radeon/btcd.h`

Purpose: Register-definition header for BTC-family power-management, memory-controller, ULV, and PCIe link-control programming.

Important symbols/configuration:
- Power-management control register and bitfields: `GENERAL_PWRMGT`, `ENABLE_GEN2PCIE`, `VOLT_PWRMGT_EN`, `DYN_SPREAD_SPECTRUM_EN`, `AC_DC_SW`.
- Current DPM profile register: `TARGET_AND_CURRENT_PROFILE_INDEX` with `CURRENT_PROFILE_INDEX_*`.
- BIF/CG handshake fields: `CG_BIF_REQ_AND_RSP`, `CG_CLIENT_REQ`, etc.
- ULV and deep-sleep controls: `SCLK_PSKIP_CNTL`, `CG_ULV_CONTROL`, `CG_ULV_PARAMETER`.
- Memory-controller timing and refresh registers: `MC_ARB_*`, `MC_SEQ_*`, `MC_PMG_*`, LP variants, and bitfield macros like `POWERMODE0()` and `STATE0()`.
- SMC-stop polling register: `LB_SYNC_RESET_SEL`.
- PCIe speed-control register fields: `PCIE_LC_SPEED_CNTL`, `LC_GEN2_EN_STRAP`, `LC_HW_VOLTAGE_IF_CONTROL`, `LC_OTHER_SIDE_SUPPORTS_GEN2`, etc.

Dependencies:
- Pure macro header; consumed by `btc_dpm.c` and any other ASIC-specific code touching these MMIO registers.
- Assumes the broader driver provides `RREG32`, `WREG32`, `WREG32_P`, and PCIe-port register helpers.

Integration role:
- Supplies the ABI-like register interface that the BTC DPM code writes directly. Without it, the large register tables and control paths in `btc_dpm.c` would be unreadable.

Risks:
- No type safety or register grouping; callers can easily mix raw addresses and bitfields incorrectly.
- Some macros use hard-coded shifts/masks with no validation, so errors propagate silently into MMIO writes.

Study notes:
- Best read alongside `btc_dpm.c`: many “magic” values in the triplet arrays correspond to these registers even when not symbolized there.
- The LP timing register pairs explain the MC table postprocessing and ULV DRAM-timing code paths.

## `sources/bpf-next/drivers/gpu/drm/radeon/cayman_blit_shaders.h`

Purpose: Statically generated default 3D-engine state used for blit operations on Cayman-class hardware, avoiding linkage to the full 3D driver.

Important symbols/configuration:
- `cayman_default_state[]` is a command/register state stream containing packet headers and register payloads for DB, PA, SPI, SQ, VGT, and CB setup.
- Comments annotate many payload words with register names such as `DB_RENDER_CONTROL`, `PA_SC_CLIPRECT_0_TL`, `SPI_PS_IN_CONTROL_0`, `CB_COLOR_CONTROL`, `VGT_VERTEX_REUSE_BLOCK_CNTL`.
- `cayman_default_size` exposes `ARRAY_SIZE(cayman_default_state)` for callers.

Dependencies:
- Relies on `u32` and `ARRAY_SIZE`.
- Intended for code that submits these words directly to the GPU command processor / ring as prebuilt state.

Integration role:
- Provides binary-tooling-relevant baked GPU state for a blit path in the DRM driver.
- Encapsulates shader/state boilerplate so the memory-copy/blit path can reuse the 3D engine without importing a full rendering stack.

Risks:
- The table is opaque binary-like data; small edits are hard to review and easy to break.
- Because this is hand-generated static state, drift from hardware expectations or packet format changes would be hard to detect without hardware testing.
- No symbolic packet-builder abstraction here, so consumers must trust ordering and sizing exactly.

Study notes:
- Treat this header as firmware-like data, not normal control logic.
- The leading `0xc0..6900` words are packet headers; the following words are the register payload blocks they describe.
- Comments are the only local documentation, so they are the primary guide for mapping offsets to graphics-pipeline state.
