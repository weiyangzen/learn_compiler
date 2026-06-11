## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.c`
- Purpose: main ATOMBIOS parser/executor for Radeon display, clocks, power, voltage, VRAM, and BIOS scratch-register coordination; it converts firmware tables and command tables into driver-native connector, PLL, spread-spectrum, TV/LVDS, PM, and voltage state data.
- Important symbols/config: `radeon_lookup_i2c_gpio*`, `radeon_get_atom_connector_info_from_object_table()`, `radeon_get_atom_connector_info_from_supported_devices_table()`, `radeon_atom_get_clock_info()`, `radeon_atombios_get_*_ss_info()`, `radeon_atombios_get_power_modes()`, `radeon_atom_get_clock_dividers()`, `radeon_atom_set_voltage()`, `radeon_atom_get_voltage_table()`, `radeon_atom_init_mc_reg_table()`, plus many versioned `union` overlays for ATOM tables (`firmware_info`, `igp_info`, `power_info`, `voltage_object_info`, `vram_info`).
- Dependencies/integration: heavily depends on `atom_parse_data_header()`, `atom_parse_cmd_header()`, `atom_execute_table()`, Radeon ASIC-family macros (`ASIC_IS_DCE*`, `CHIP_*`), DRM connector/EDID helpers, I2C creation/lookup, encoder/connector registration helpers, and register read/write macros for scratch state.
- Risks/study notes: this code is version-gated and table-layout-sensitive; many paths trust BIOS-provided offsets/sizes and then manually walk variable-length records, so off-by-size/table-version mistakes are high-risk. Board-specific quirks materially change connector typing, DDC routing, and HPD interpretation; connector/power bugs often trace back here rather than later display code.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.h`
- Purpose: small private header exposing the ATOMBIOS-facing entry points used elsewhere in the Radeon DRM driver.
- Important symbols/config: declarations for `radeon_atom_get_tv_timings()`, `radeon_add_atom_encoder()`, and `radeon_atom_backlight_init()`.
- Dependencies/integration: forward-declares DRM/Radeon core structs and keeps ATOMBIOS call sites decoupled from the very large implementation file.
- Risks/study notes: header surface is intentionally tiny; most ATOMBIOS functionality stays private to `radeon_atombios.c`, so cross-file understanding requires reading callers in display/power code rather than expecting a richer interface here.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atpx_handler.c`
- Purpose: ACPI ATPX handler for muxed/hybrid laptop graphics; discovers ATPX, validates capabilities, powers the dGPU, switches display/I2C muxes, and registers a `vga_switcheroo` handler.
- Important symbols/config: `struct radeon_atpx_functions`, `struct radeon_atpx`, singleton `radeon_atpx_priv`, ACPI payload structs (`atpx_verify_interface`, `atpx_px_params`, `atpx_power_control`, `atpx_mux`), and control flow through `radeon_atpx_call()`, `radeon_atpx_validate()`, `radeon_atpx_switchto()`, `radeon_atpx_power_state()`, `radeon_register_atpx_handler()`.
- Dependencies/integration: depends on ACPI object evaluation, PCI display-device enumeration, upstream bridge `bridge_d3` capability, and `vga_switcheroo`; hybrid detection changes whether legacy ATPX power control is used.
- Risks/study notes: logic is global/singleton and assumes one ATPX topology; BIOS capability bits are not fully trustworthy, so `validate()` patches behavior based on PX flags. The code treats IGD power control as unsupported and uses hardcoded delays for dGPU power-off, which are likely firmware-contract requirements.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.c`
- Purpose: HDMI/DP audio orchestration for DCE2+ Radeon GPUs, including per-generation function-table selection, ELD/SAD speaker data programming, ACR/DTO setup, infoframe programming, mute/DPMS handling, and Linux DRM audio-component binding.
- Important symbols/config: generation-specific `radeon_audio_basic_funcs`/`radeon_audio_funcs` tables (`r600_*`, `dce32_*`, `dce4_*`, `dce6_*`), pin inventory via `pin_offsets`, init/detect paths (`radeon_audio_init()`, `radeon_audio_detect()`), mode programming (`radeon_audio_hdmi_mode_set()`, `radeon_audio_dp_mode_set()`), ACR helpers (`radeon_audio_calc_cts()`, `radeon_audio_acr()`), and component callbacks (`radeon_audio_component_*`).
- Dependencies/integration: relies on encoder-private DIG/AFMT state, EDID parsing helpers (`drm_edid_to_sad`, speaker allocation, ELD access), ASIC-family audio backends in `dce6_afmt.h`/`evergreen_hdmi.h`, and the DRM component framework for HDA cooperation.
- Risks/study notes: audio enablement is connector-state-driven and pin-sharing aware; bugs can come from incorrect encoder-to-pin association rather than register programming. ACR falls back to computed CTS/N for uncommon clocks, so timing issues on odd modes likely involve this path.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.h`
- Purpose: private audio interface definition shared across Radeon display/audio source files.
- Important symbols/config: endpoint access macros `RREG32_ENDPOINT`/`WREG32_ENDPOINT`, backend vtables `struct radeon_audio_basic_funcs` and `struct radeon_audio_funcs`, public lifecycle/control declarations (`radeon_audio_init`, `detect`, `mode_set`, `dpms`, component-facing register helpers), and DCE3.2-specific helper prototypes.
- Dependencies/integration: ties generic audio orchestration to generation-specific implementations supplied in other source files; function-pointer layout mirrors the call pattern in `radeon_audio.c`.
- Risks/study notes: the contract is capability-by-NULL-function-pointer; missing hooks are expected on some generations, so callers must remain defensive as they do in `radeon_audio.c`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_benchmark.c`
- Purpose: simple in-driver BO move benchmark for copy engines, measuring VRAM/GTT transfer throughput via DMA and blit paths.
- Important symbols/config: copy-method constants, `RADEON_BENCHMARK_ITERATIONS`, common mode-size table, and core helpers `radeon_benchmark_do_move()`, `radeon_benchmark_move()`, `radeon_benchmark()`.
- Dependencies/integration: uses Radeon BO create/reserve/pin/unpin APIs, `radeon_copy_dma()`, `radeon_copy_blit()`, fence wait/unref, and logs throughput with `DRM_INFO`.
- Risks/study notes: benchmark is synchronous and fence-waits after every copy, so it measures end-to-end serialized throughput rather than queue depth/latency hiding. Error cleanup is manual but straightforward; the biggest behavioral dependency is whether the ASIC advertises DMA/blit copy hooks.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_bios.c`
- Purpose: BIOS acquisition layer; tries multiple firmware sources and several “disabled ROM” hardware bring-up sequences to populate `rdev->bios` and detect ATOM vs COMBIOS.
- Important symbols/config: fetch paths `radeon_atrm_get_bios()`, `radeon_acpi_vfct_bios()`, `igp_read_bios_from_vram()`, `radeon_read_bios()`, `radeon_read_platform_bios()`, family-specific disabled-ROM readers (`ni_*`, `r700_*`, `r600_*`, `avivo_*`, `legacy_*`), and top-level `radeon_get_bios()`.
- Dependencies/integration: depends on PCI ROM mapping, ACPI ATRM/VFCT tables, I/O memory mapping, and direct register programming to temporarily re-enable ROM access on posted/disabled devices.
- Risks/study notes: this is hardware-fragile code with many save/restore register sequences; failures here can masquerade as later ATOM parsing problems. Final validation is minimal but important: x86 ROM signature, data-structure offsets, and `"ATOM"/"MOTA"` detection drive the rest of initialization.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_clocks.c`
- Purpose: clock discovery and legacy clock control fallback; fills PLL limits/default clocks from ATOMBIOS/COMBIOS/Open Firmware or generic heuristics, and implements older direct-engine/memory clock programming and clock-gating control.
- Important symbols/config: `radeon_legacy_get_engine_clock()`, `radeon_legacy_get_memory_clock()`, `radeon_read_clocks_OF()`, `radeon_get_clock_info()`, `calc_eng_mem_clock()`, `radeon_legacy_set_engine_clock()`, `radeon_legacy_set_clock_gating()`.
- Dependencies/integration: combines BIOS-derived PLL metadata with raw PLL/MMIO register reads/writes via `RREG32_PLL`/`WREG32_PLL`; defers first to `radeon_atom_get_clock_info()` or `radeon_combios_get_clock_info()`.
- Risks/study notes: heavy family/revision branching and hardcoded fallback PLL limits make this sensitive to undocumented variants. The legacy gating code directly toggles many block force-on bits; it is valuable for understanding old ASIC power behavior but also a likely source of hangs on misidentified hardware.
