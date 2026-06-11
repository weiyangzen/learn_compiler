## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c`
- Purpose: DCE audio backend for HDMI/DP/DP-MST; implements `audio_funcs` for Azalia register access, sink descriptor programming, HBR exposure, wall DTO setup, endpoint validation, init/create/destroy.
- Important symbols/config: `write_indirect_azalia_reg`/`read_indirect_azalia_reg`, `check_audio_bandwidth_hdmi`, `check_audio_bandwidth_dp`, `calculate_required_audio_bw_in_symbols`, `calculate_available_hblank_bw_in_symbols`, `dce_aud_az_configure`, `dce_aud_wall_dto_setup`; depends on `fixed31_32`, link-rate enums, `audio_info`, `audio_crtc_info`, `audio_dp_link_info`, and register helpers/macros.
- Integration role / risks / study notes: converts EDID-derived audio capabilities into Azalia pin/function registers and DTO programming; visible risks include sparse validation (`audio_info` dereferenced in `dce_aud_az_configure`), TODO-marked writes to possibly read-only/global regs, DP 8b/10b SST bandwidth path explicitly skipped, and hand-packed `display_name[0..17]` register writes that assume fixed sink-name storage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`
- Purpose: register/field description header for DCE audio blocks plus the concrete `struct dce_audio` wrapper around generic `struct audio`.
- Important symbols/config: `AUD_COMMON_REG_LIST`, `AUD_COMMON_MASK_SH_LIST`, `struct dce_audio_registers`, `struct dce_audio_shift`, `struct dce_audio_mask`; these macros map ASIC-specific MMIO layouts into a common implementation.
- Integration role / risks / study notes: this is the ABI surface between per-ASIC register tables and `dce_audio.c`; study how `*_MASK_SH_LIST` and `*_REG_LIST` are instantiated elsewhere, and note that some fields exist only on newer ASICs (`DCCG_AUDIO_DTO2_USE_512FBR_DTO`).

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.c`
- Purpose: software-driven DP AUX/I2C-over-AUX engine for DCE110-style hardware, including register arbitration, request framing, reply parsing, timeout programming, raw transfers, DMUB fallback, and retry policy.
- Important symbols/config: `acquire_engine`/`release_engine`, `submit_channel_request`, `read_channel_reply`, `get_channel_status`, `dce_aux_configure_timeout`, `dce_aux_transfer_raw`, `dce_aux_transfer_dmub_raw`, `dce_aux_transfer_with_retries`; uses `dal_ddc_open/close`, event logging, `dm_helper_dmub_aux_transfer_sync`, and AUX reply enums.
- Integration role / risks / study notes: sits between `ddc_service` and link training/DDC consumers; retry policy is nuanced (`AUX_ACKM`, AUX defer, timeout-as-defer after prior defer, DPIA special delay). Visible risks are heavy polling/udelay/fsleep behavior, payload mutation during ACKM handling, and logic split between direct DCE and DMUB paths that must stay behaviorally aligned.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`
- Purpose: AUX engine register/mask declarations, timeout constants, base/derived engine structs, and transfer API declarations.
- Important symbols/config: `AUX_COMMON_REG_LIST*`, `DCE_AUX_MASK_SH_LIST`, `AUX_TIMEOUT_PERIOD`, `SW_AUX_TIMEOUT_PERIOD_MULTIPLIER`, `struct dce_aux`, `struct aux_engine_dce110`, `struct dce_aux_funcs`.
- Integration role / risks / study notes: header defines the common register-field contract consumed by `dce_aux.c` and ASIC register tables; note the optional `configure_timeout` hook and that `destroy` in `dce_aux_funcs` uses `struct aux_engine **`, not `struct dce_aux **`, so call sites need exact type discipline.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.c`
- Purpose: pixel clock generation logic across DCE/DCN generations: PLL divider calculation, ATOMBIOS adjustment, spread-spectrum handling, HDMI deep-color resync, DP DTO programming, and per-generation constructor/function-table selection.
- Important symbols/config: `calculate_fb_and_fractional_fb_divider`, `calculate_pixel_clock_pll_dividers`, `pll_adjust_pix_clk`, `enable_spread_spectrum`, `dce110_program_pix_clk`, `dcn3*_program_pix_clk`, `video_optimized_pixel_rates`, `look_up_in_video_optimized_rate_tlb`; depends on ATOMBIOS callbacks, `clk_mgr`, `dccg`, `fixed31_32`, and `clock_source_funcs`.
- Integration role / risks / study notes: this is the bridge from mode timing requests to hardware/BIOS clock programming; key study areas are the DCE PLL path versus later DP_DTO-only paths. Visible risk: `calculate_pixel_clock_pll_dividers` initializes `err_tolerance` to `MAX_PLL_CALC_ERROR` despite comments claiming it starts minimal, so tolerance search/readability deserves scrutiny.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.h`
- Purpose: register-list macros, field descriptors, concrete `dce110_clk_src` state, and constructor declarations for DCE/DCN clock sources.
- Important symbols/config: `CS_COMMON_REG_LIST_*`, `CS_COMMON_MASK_SH_LIST_*`, `struct dce110_clk_src_regs`, `struct dce110_clk_src_shift`, `struct dce110_clk_src_mask`, `struct dce110_clk_src`, `struct pixel_rate_range_table_entry`.
- Integration role / risks / study notes: this header is the per-ASIC binding layer for the generic clock-source code; note that DTO register arrays are sized by `MAX_PIPES`, and that the same struct carries both old PLL state and newer DP DTO registers, so generation-specific unused fields are expected.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.c`
- Purpose: DMCU microcontroller control for DCE/DCN: IRAM loading, PSR command transport, DMCU init/version queries, optional PHY lock/unlock, EDID CEA forwarding, and secure-display CRC notifications.
- Important symbols/config: command IDs like `PSR_ENABLE`, `MCP_INIT_DMCU`, `MCP_SEND_EDID_CEA`; function tables `dce_funcs`, `dcn10_funcs`, `dcn20_funcs`, `dcn21_funcs`; helpers such as `dcn10_dmcu_init`, `dcn10_dmcu_setup_psr`, `dcn20_lock_phy`, `dcn10_recv_amd_vsdb`.
- Integration role / risks / study notes: it mediates host-to-microcontroller mailbox traffic for PSR/backlight/EDID sideband features; visible risks are many magic offsets/command numbers, long polling loops around `MASTER_COMM_INTERRUPT`, and behavior branches gated by `dmcu_state`/`auto_load_dmcu`/PSP scratch values that are easy to regress.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.h`
- Purpose: register lists, field macros, mailbox payload unions, and create/destroy prototypes for the DMCU block.
- Important symbols/config: `DMCU_*_REG_LIST`, `DMCU_MASK_SH_LIST_*`, `struct dce_dmcu_registers`, `struct dce_dmcu_shift`, `struct dce_dmcu_mask`, and PSR payload unions `dce_dmcu_psr_config_data_reg{1,2,3}`.
- Integration role / risks / study notes: the bitfield unions document the mailbox ABI used by `dce_dmcu.c`; these layouts are critical for firmware compatibility, especially `allow_smu_optimizations` in reg1 and PSR-level packing in reg3.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.c`
- Purpose: thin I2C dispatch layer that detects OEM BIOS-defined devices and routes commands to either hardware I2C or software bit-banging.
- Important symbols/config: `dce_i2c_oem_device_present` queries BIOS `fw_info.oem_i2c_*` and `get_i2c_info`; `dce_i2c_submit_command` prefers `acquire_i2c_hw_engine` then falls back to `dce_i2c_submit_command_sw`.
- Integration role / risks / study notes: this file is mostly policy glue; the main behavior to verify is fallback correctness and that `ddc`/`cmd` null checks stop early before lower layers touch GPIO or MMIO.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.h`
- Purpose: small public header for the DCE I2C dispatch helpers.
- Important symbols/config: includes `core_types`, `dce_i2c_hw.h`, `dce_i2c_sw.h`; exports `dce_i2c_oem_device_present` and `dce_i2c_submit_command`.
- Integration role / risks / study notes: this is intentionally thin; most implementation detail lives in the HW/SW submodules.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c`
- Purpose: MMIO-driven DDC/I2C engine implementation with arbitration, buffer packing, transaction programming, status polling, reply extraction, and generation-specific constructor tuning.
- Important symbols/config: `setup_engine`, `process_transaction`, `execute_transaction`, `get_channel_status`, `set_speed`, `acquire_i2c_hw_engine`, `dce_i2c_hw_engine_submit_payload`, `dce_i2c_submit_command_hw`; relies on `resource_pool`, GPIO/DDC open/close, and `DC_I2C_*` register fields.
- Integration role / risks / study notes: this is the fast path for EDID/DDC/HDCP-style traffic. Visible risks include subtle arbitration/reset sequences, the `cntl_stuck_hw_workaround` dependency on a known stuck-state quirk, and a code-reading concern that `buffer_used_bytes += length + 1` occurs after write loops decrement `length`, which appears to undercount buffered write payload bytes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h`
- Purpose: hardware I2C engine enums, constants, register/field declarations, request structs, and constructor/API prototypes.
- Important symbols/config: status/action enums, timing constants like `I2C_SETUP_TIME_LIMIT_*`, `I2C_HW_BUFFER_SIZE_*`, `TRANSACTION_TIMEOUT_IN_I2C_CLOCKS`, plus `struct dce_i2c_hw`, `struct dce_i2c_registers`, `struct i2c_request_transaction_data`.
- Integration role / risks / study notes: this header defines the contract used by `dce_i2c_hw.c` and ASIC register tables; the per-generation mask lists show incremental hardware features such as `SEND_RESET_LENGTH`, memory power control, and explicit `CLK_EN`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.c`
- Purpose: software I2C fallback implemented by bit-banging DDC GPIO lines for start/stop, byte write/read, ACK/NACK handling, and multi-payload commands.
- Important symbols/config: `start_sync_sw`, `stop_sync_sw`, `write_byte_sw`, `read_byte_sw`, `i2c_write_sw`, `i2c_read_sw`, `dce_i2c_sw_engine_set_speed`, `dce_i2c_submit_command_sw`; depends on `dal_ddc_open/close`, `dal_gpio_get_value`, and `dal_gpio_set_value`.
- Integration role / risks / study notes: used when no HW engine is available or supported; visible risks are entirely timing/polling based (`udelay` loops, clock stretching timeout math, minimal retries), so this path is sensitive to platform latency and GPIO behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.h`
- Purpose: declarations and small constants for the software I2C engine.
- Important symbols/config: defaults `DCE_I2C_DEFAULT_I2C_SW_SPEED`, `I2C_SW_RETRIES`, `I2C_SW_TIMEOUT_DELAY`, and `struct dce_i2c_sw`.
- Integration role / risks / study notes: header is straightforward; the low default speed and timeout constants explain the conservative behavior seen in the bit-banged implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.c`
- Purpose: DCE input pixel processor implementation for cursor programming, prescale, legacy input LUT loading, and simple degamma selection.
- Important symbols/config: `dce_ipp_cursor_set_position`, `dce_ipp_cursor_set_attributes`, `dce_ipp_program_prescale`, `dce_ipp_program_input_lut`, `dce_ipp_set_degamma`, plus SI-specific `dce60_ipp_set_degamma`; depends on `ipp_funcs`, `dc_gamma`, cursor structs, and LUT/power-control registers.
- Integration role / risks / study notes: this is the front-end color/cursor block for a pipe. Visible risks are limited validation of cursor format and gamma entry count, direct power toggling of LUT memory, and generation differences around `CURSOR2_DEGAMMA_MODE` that are handled by separate function tables.
