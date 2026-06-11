## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_si.h`
Purpose: static Southern Islands clear-state data for Radeon context registers. This is a table-only header that defines the default register image used for `SECT_CONTEXT` sections.

Important symbols/configuration:
- `si_SECT_CONTEXT_def_1` .. `si_SECT_CONTEXT_def_7`: contiguous register-default arrays, with comments naming each register and `HOLE` entries preserving sparse register address space.
- `si_SECT_CONTEXT_defs`: maps each array to a base register offset (`0x0000a000` etc.) and element count.
- `si_cs_data`: top-level section list, terminating with `{ NULL, SECT_NONE }`.

Dependencies and integration:
- Includes `clearstate_defs.h` for `struct cs_extent_def`, `struct cs_section_def`, and section identifiers.
- Likely consumed by command-stream clear-state initialization/validation code that replays default context state for SI GPUs.

Risks:
- Positional encoding is fragile: array order must exactly match hardware register ordering implied by each base offset.
- `HOLE` placeholders are semantically important; deleting or shifting them would corrupt later register mappings.
- Values are raw `u32` hardware encodings, so mistakes are silent and hardware-specific.

Study notes:
- Common defaults stand out: scissor BR defaults to `0x40004000`, Z max defaults to `0x3f800000` (float 1.0), masks are often all-ones, and many color/depth base registers initialize to zero.
- This file is ABI-like data, not logic; understanding consumers of `si_cs_data` is necessary to know when these defaults are emitted.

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

## `sources/bpf-next/drivers/gpu/drm/radeon/dce3_1_afmt.c`
Purpose: DCE3.x audio formatter support for HDMI/DP. It programs sink audio capabilities, audio clock DTOs, HDMI ACR values, packet emission, and AVMUTE state.

Important symbols/configuration:
- Speaker allocation writers: `dce3_2_afmt_hdmi_write_speaker_allocation()`, `dce3_2_afmt_dp_write_speaker_allocation()`.
- SAD programming: `dce3_2_afmt_write_sad_regs()` maps CEA SAD formats to codec descriptor registers via `eld_reg_to_type`.
- Audio DTO: `dce3_2_audio_set_dto()` selects DTO0/DTO1 based on `dig->dig_encoder` and chooses `dto_phase`/wallclock ratio from the target pixel clock.
- HDMI transport helpers: `dce3_2_hdmi_update_acr()`, `dce3_2_set_audio_packet()`, `dce3_2_set_mute()`.

Dependencies:
- Uses `linux/hdmi.h`, `drm/drm_edid.h`, Radeon core/audio headers, and `r600d.h` register definitions.
- Reads `struct cea_sad`, `struct drm_encoder`, `struct radeon_encoder_atom_dig`, and hardware endpoint registers.

Integration role:
- Converts parsed EDID/ELD audio capabilities into hardware codec register state.
- Keeps HDMI/DP audio transport synchronized with the active pixel clock.

Risks:
- This path hardcodes endpoint/pin `0`; it is less dynamic than later DCE generations.
- Most functions assume encoder-private structures are valid; only DTO code explicitly checks some nulls.
- Codec coverage is selective: unsupported/omitted descriptor slots stay zero.
- Packet settings use fixed magic values like `HDMI0_AUDIO_PACKETS_PER_LINE(3)`.

Study notes:
- The PCM SAD path aggregates `stereo_freqs` specially, while compressed formats stop after the best matching descriptor.
- Compare with DCE6: the same SAD/speaker logic exists, but DCE6 adds per-pin routing and indexed endpoint access.

## `sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.c`
Purpose: DCE6+ AFMT/audio endpoint support. It generalizes the older DCE3 audio path to multiple endpoint pins, adds synchronized indexed register access, and handles HDMI/DP DTO programming including a DCE8-specific DP clock quirk.

Important symbols/configuration:
- Indexed endpoint accessors:
  - `dce6_endpoint_rreg()`
  - `dce6_endpoint_wreg()`
  Both serialize access with `rdev->end_idx_lock`.
- Pin discovery/routing:
  - `dce6_afmt_get_connected_pins()`
  - `dce6_audio_get_pin()`
  - `dce6_afmt_select_pin()`
- Sink capability programming:
  - `dce6_afmt_write_latency_fields()`
  - `dce6_afmt_hdmi_write_speaker_allocation()`
  - `dce6_afmt_dp_write_speaker_allocation()`
  - `dce6_afmt_write_sad_regs()`
- Control/clocking:
  - `dce6_audio_enable()`
  - `dce6_hdmi_audio_set_dto()`
  - `dce6_dp_audio_set_dto()`

Dependencies:
- Includes `dce6_afmt.h`, Radeon/audio headers, `sid.h`, DRM encoder lists, and uses `ASIC_IS_DCE8()` plus `radeon_audio_decode_dfs_div()`.

Integration role:
- Serves as the AFMT helper layer for newer display engines where audio endpoints are multiplexed per digital encoder/pin.
- It is the glue between DRM encoder objects, Radeon DIG encoder private state, and AZ codec endpoint registers.

Risks:
- Endpoint register access depends on correct locking; the indexed register window is shared mutable state.
- `dce6_audio_get_pin()` finds a free connected pin by scanning encoders, but there is no reservation protocol here; exclusivity is external.
- Many helpers silently return if `dig`, `afmt`, or `pin` is missing, which avoids crashes but can hide configuration bugs.
- DCE8 DP DTO programming adjusts the clock using a dentist divider; bad divider decode would misclock audio.

Study notes:
- Key generational change from DCE3: per-pin programming replaces hardcoded endpoint 0.
- `dce6_endpoint_wreg()` differs by ASIC family:
  - DCE8 writes raw register indices
  - earlier DCE6/7 paths need `AZ_ENDPOINT_REG_WRITE_EN | AZ_ENDPOINT_REG_INDEX(reg)`

## `sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.h`
Purpose: private header for the DCE6 AFMT implementation, exposing the helper surface needed by the rest of the Radeon display/audio stack.

Important symbols/configuration:
- Forward declarations for DRM and Radeon types keep the header lightweight.
- Declares endpoint accessors, SAD/speaker/latency writers, pin selection, and HDMI/DP DTO programming helpers.

Dependencies:
- Assumes consumers already have integer and Radeon/DRM type definitions available from broader driver includes.

Integration role:
- Defines the intended externally callable DCE6 AFMT API without exposing internal pin-scanning details.

Risks:
- The `.c` file contains non-static helpers not declared here, notably `dce6_audio_get_pin()` and `dce6_audio_enable()`. If other translation units need them, this omission would force ad hoc declarations or indicate incomplete API surfacing.
- Minimal includes reduce compile coupling but make the header sensitive to include-order assumptions.

Study notes:
- This header is intentionally small; most behavior is encoded in the `.c` file rather than via macros or inline helpers.
- Comparing declared functions with the implementation is useful for spotting which routines are meant as public backend hooks versus local support code.
