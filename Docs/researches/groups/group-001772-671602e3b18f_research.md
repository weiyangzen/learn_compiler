## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_crtc.c`
- Purpose: AtomBIOS-backed CRTC programming for Radeon KMS. It handles mode timing, DPMS, overscan/scaler setup, PLL/spread-spectrum programming, framebuffer base programming, and helper registration for the DRM CRTC lifecycle.
- Important symbols:
  - `atombios_overscan_setup`, `atombios_scaler_setup`: map DRM scaling/TV mode state onto Atom command tables.
  - `atombios_crtc_dpms`: sequences enable/blank/memreq/vblank/LUT updates and recomputes PM clocks.
  - `atombios_set_crtc_dtd_timing`, `atombios_crtc_set_timing`: translate `drm_display_mode` into Atom timing parameter blocks.
  - `atombios_adjust_pll`, `atombios_crtc_prepare_pll`, `atombios_crtc_set_pll`, `atombios_crtc_program_pll`, `atombios_crtc_program_ss`: the core clock path, with many ASIC/table-version branches.
  - `dce4_crtc_do_set_base`, `avivo_crtc_do_set_base`: program scanout surface addresses, pixel format, tiling, LUT bypass, viewport, and pitch.
  - `radeon_atom_pick_pll`: family-specific PLL allocation/sharing policy across DP and non-DP outputs.
- Dependencies/configuration: heavy use of AtomBIOS command tables (`GetIndexIntoMasterTable`, `atom_execute_table`), Radeon ASIC family macros, DRM mode/FB types, VRAM BO pinning APIs, and register macros like `WREG32/RREG32`.
- Integration role: this is the CRTC-side counterpart to encoder/DP code. It consumes encoder-selected clocks/modes, picks or shares PLLs, programs hardware scanout state, and exposes `drm_crtc_helper_funcs`.
- Risks:
  - Extremely branchy family/table-version handling; unsupported revisions often degrade by logging and returning partial defaults.
  - PLL sharing/disabling logic is stateful; mistakes can blank another active CRTC.
  - `dce4_crtc_do_set_base`/`avivo_crtc_do_set_base` pin the target BO early; later format/tiling validation failures return immediately, which is a good place to inspect for pin-leak/error-path issues.
  - Precision-sensitive paths exist for deep-color and spread-spectrum math.
- Study notes: follow the modeset flow in order: `mode_fixup` -> `prepare_pll` -> `pick_pll` -> `mode_set` -> `set_base` -> encoder enable. The inline comments around legacy PLL bugs and DP/DCPLL selection are especially useful for architecture understanding.

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_dp.c`
- Purpose: DisplayPort support built around AtomBIOS AUX transactions and software-managed link training.
- Important symbols:
  - `radeon_atom_copy_swap`: endian shim for Atom scratch buffers.
  - `radeon_process_aux_ch`, `radeon_dp_aux_transfer_atom`, `radeon_dp_aux_init`: AUX transport layer over Atom `ProcessAuxChannelTransaction`.
  - `radeon_dp_getdpcd`, `radeon_dp_probe_oui`, `radeon_dp_get_panel_mode`: sink capability discovery.
  - `radeon_dp_get_dp_link_config`, `radeon_dp_set_link_config`, `radeon_dp_mode_valid_helper`: lane/rate selection and mode admission.
  - `radeon_dp_link_train_*` and `radeon_dp_link_train`: source/sink programming, clock recovery, channel EQ, TP1/TP2/TP3 handling.
- Dependencies/configuration: uses `drm_dp_helper` extensively, Atom `DPEncoderService`, DIG encoder/transmitter helpers from encoder code, and `radeon_i2c_chan` AUX state.
- Integration role: sits between connector detection/capability parsing and encoder bring-up. Encoder DPMS-on paths call into link training after transmitter enable.
- Risks:
  - Atom AUX writes are limited to 12-byte payloads and reads to 16-byte payloads in this path; larger operations rely on caller chunking.
  - Training retries and delays are fixed and conservative; marginal links may still fail.
  - `dp_info.use_dpencoder` flips behavior based on Atom table revision, so firmware differences materially change training control flow.
- Study notes: read `radeon_dp_link_train()` together with encoder DPMS code. The split between source-side programming (`atombios_dig_*` / `DPEncoderService`) and sink-side DPCD writes is the key structure.

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_encoders.c`
- Purpose: AtomBIOS encoder management for DAC/TMDS/LVDS/DVO/UNIPHY/eDP/DP, including backlight control, encoder mode selection, DIG routing, external bridges, DPMS, and encoder object creation.
- Important symbols:
  - Backlight path: `atombios_get_backlight_level`, `atombios_set_backlight_level`, `radeon_atom_backlight_init/exit`.
  - Mode selection/fixup: `radeon_atom_mode_fixup`, `atombios_get_encoder_mode`.
  - Per-encoder table drivers: `atombios_dac_setup`, `atombios_tv_setup`, `atombios_dvo_setup`, `atombios_digital_setup`.
  - DIG control: `atombios_dig_encoder_setup2`, `atombios_dig_transmitter_setup2`, `atombios_set_edp_panel_power`, `atombios_external_encoder_setup`.
  - Lifecycle hooks: `radeon_atom_encoder_prepare`, `radeon_atom_encoder_mode_set`, `radeon_atom_encoder_commit`, `radeon_atom_encoder_disable`, plus helper tables.
  - Resource assignment: `radeon_atom_pick_dig_encoder`, `radeon_atom_release_dig_encoder`, `radeon_add_atom_encoder`.
- Dependencies/configuration: DRM encoder helpers, ACPI/video backlight policy, DMI/PCI quirks, Radeon audio hooks, DP helpers, AtomBIOS command tables, and many encoder-private structs (`radeon_encoder_atom_dig`, `radeon_encoder_atom_dac`).
- Integration role: this is the encoder-side control plane. It interprets connector type and policy into Atom encoder/transmitter commands, coordinates with CRTC setup, owns DIG encoder allocation, and wires up helper callbacks during device init.
- Risks:
  - Extensive union overlay plus table-version switching is fragile; config bytes are reused across revisions and easy to misread.
  - DIG encoder assignment depends on ASIC topology, DMI quirks, and link selection; mistakes cause dark panels or encoder conflicts.
  - eDP/DPMS/backlight ordering is delicate, especially around panel power and bridge quirks like `TRAVIS`.
  - `atombios_get_encoder_mode` assumes a connector can be found and is central to many downstream branches.
- Study notes: the architecture comments above `atombios_dig_encoder_setup2` and the logic in `radeon_atom_pick_dig_encoder` are the best entry points for understanding display routing on DCE3+ parts.

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_i2c.c`
- Purpose: hardware-assisted I2C transactions via AtomBIOS `ProcessI2cChannelTransaction`.
- Important symbols:
  - `TARGET_HW_I2C_CLOCK`: fixed Atom request speed (`50`).
  - `ATOM_MAX_HW_I2C_WRITE` / `ATOM_MAX_HW_I2C_READ`: Atom interface limits, not hardware limits.
  - `radeon_process_i2c_ch`: single low-level transaction builder using Atom scratch space.
  - `radeon_atom_hw_i2c_xfer`: Linux `i2c_adapter` transfer entry point with chunking.
  - `radeon_atom_hw_i2c_func`: advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.
- Dependencies/configuration: `radeon_i2c_chan`, Atom scratch mutexing, Linux I2C core, and `radeon_atom_copy_swap` for readback conversion.
- Integration role: provides the bus transport for DDC/EDID and related connector-side I2C operations when Radeon uses Atom-backed HW I2C instead of bit-banging.
- Risks:
  - Writes longer than 3 bytes are split into multiple Atom transactions; devices that require atomic multi-byte write semantics may be sensitive.
  - The register-index convention (`buf[0]` as `ucRegIndex`, remaining bytes packed into a 16-bit field) is Atom-specific and easy to misuse.
  - Error reporting is coarse: any non-success Atom status becomes `-EIO`.
- Study notes: compare this with the DP AUX path; both use Atom scratch-buffer transactions and explicit mutexing, but AUX has its own packet framing while HW I2C exposes Linux `i2c_msg` chunking.

## `sources/bpf-next/drivers/gpu/drm/radeon/avivod.h`
- Purpose: register/bitfield definitions for Avivo-era display blocks and legacy VGA interaction.
- Important symbols:
  - CRTC/display surface registers: `D1CRTC_CONTROL`, `D1CRTC_STATUS`, `D1CRTC_UPDATE_LOCK`, `D1GRPH_PRIMARY_SURFACE_ADDRESS`, and D2 equivalents.
  - VGA suppression/control: `D1VGA_CONTROL`, `D2VGA_CONTROL`, `DVGA_CONTROL_*`.
  - VGA memory/render path: `VGA_HDP_CONTROL`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_RENDER_CONTROL`.
- Dependencies/configuration: consumed by low-level Radeon display code that performs direct MMIO register reads/writes.
- Integration role: acts as a hardware ABI header for Avivo/DCE display programming, especially scanout surface control and disabling legacy VGA behavior when KMS owns the display.
- Risks:
  - These are raw family-specific offsets and bit definitions; using them on the wrong generation would be unsafe.
  - The header is intentionally partial, so call sites must know when to use it versus newer Evergreen/CIK register sets.
- Study notes: the D1/D2 split mirrors separate display pipes; the VGA control bits explain why CRTC setup code explicitly zeros VGA control registers before programming scanout.
