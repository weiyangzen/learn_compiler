## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer.h`
- Public HW sequencing contract for AMD DC: declares the block-step parameter structs, `union block_sequence_params`, `enum block_sequence_func`, `struct hw_sequencer_funcs`, and helper/build/execution APIs such as `hwss_execute_sequence()` and many `hwss_add_*()` builders.
- Important configuration surfaces are the enum ordering and `MAX_HWSS_BLOCK_SEQUENCE_SIZE` (`HWSS_BLOCK_SEQUENCE_FUNC_COUNT * MAX_PIPES`), plus the large function-pointer vtable that owns end-to-end pipe/stream/clock/writeback/power sequencing. The header also exposes many “fast sequence” wrappers that take `union block_sequence_params *`, implying a generic dispatcher pattern.
- Integration/risk notes: depends heavily on `dc_types.h`, `core_status.h`, `clock_source.h`, `timing_generator.h`, `opp.h`, `link_encoder.h`, `hw_shared.h`, `dsc.h`, and core objects like `pipe_ctx`/`dc_state`. Risks are enum/union drift, step-count overruns if builders are misused, and ABI-style sensitivity where adding a new enum must stay above `HWSS_BLOCK_SEQUENCE_FUNC_COUNT` and be mirrored in dispatcher/build logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer_private.h`
- Private companion header for `hw_sequencer.h`; adds internal workarounds (`struct dce_hwseq_wa`, `struct hwseq_wa_state`), the private implementation vtable `struct hwseq_private_funcs`, and the concrete `struct dce_hwseq`.
- The private vtable covers lower-level sequencing pieces not exposed in the public contract: stream/plane disconnect, power gating, ODM updates, pipe programming, HDR setup, MALL config, DCCG interaction, and wait/update helpers. `struct dce_hwseq` carries register tables plus framebuffer aperture state (`fb_base`, `fb_top`, `fb_offset`, `uma_top`).
- Integration/risk notes: this is the ASIC-specific implementation anchor behind the public HWSS interface. Study it together with `hw_sequencer.h` to separate public orchestration from internal per-generation machinery. Risks are WA state bugs, sequence/public-private divergence, and implicit coupling to register/mask tables not shown here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/bw_fixed.h`
- Defines the fixed-point arithmetic type used by older bandwidth calculators: `struct bw_fixed { int64_t value; }` with 24 fractional bits.
- Key symbols are `BW_FIXED_BITS_PER_FRACTIONAL_PART`, range guards `BW_FIXED_MIN_I32`/`MAX_I32`, conversion helpers (`bw_int_to_fixed`, `bw_fixed_to_int`, `fixed31_32_to_bw_fixed`), arithmetic/comparison helpers, and declarations for non-inline heavy ops like `bw_mul`, `bw_floor2`, `bw_ceil2`, `bw_frc_to_fixed`.
- Integration/risk notes: used by DCE/DCN bandwidth code; relies on kernel helpers like `BUILD_BUG_ON` and `div64_u64_rem`. Risks are overflow/precision loss, especially in `bw_mod` using unsigned division on raw values, and sign/scale mistakes when mixing with other fixed formats.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/clock_source.h`
- Declares the pixel-clock generation abstraction: spread-spectrum metadata, pixel clock request structures, PLL settings, and the `struct clock_source`/`clock_source_funcs` interface.
- Important symbols are `struct pixel_clk_params`, `struct pll_settings`, `struct calc_pll_clock_source[_init_data]`, and the vtable methods `program_pix_clk`, `get_pix_clk_dividers`, `get_pixel_clk_frequency_100hz`, `override_dp_pix_clk`. Bitfield flags in `struct pixel_clk_flags` control SS, blanking, programming mode, and YCbCr420 support.
- Integration/risk notes: tied to BIOS parser types and `dc_types.h`; used by resource mapping and stream enable flows through `pipe_ctx.clock_source` and `resource_pool.clock_sources`. Risks are unit mismatches (`100hz`, `kHz`, Hz), DP-specific special cases (`requested_sym_clk`, `dp_ref_clk`), and hardware-specific PLL limits hidden behind the abstraction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/compressor.h`
- Models frame-buffer compression/FBC support through `struct compressor` and `compressor_funcs`.
- Important pieces are FBC capability/config enums (`fbc_compress_ratio`, max-resolution enums), `union fbc_physical_address`, `struct compr_addr_and_pitch_params`, and compressor state fields such as `attached_inst`, `options.bits`, surface address, panel dimensions, memory layout, and compression ratio requirements.
- Integration/risk notes: interfaces with BIOS/parser-facing types and likely panel/power paths; the struct carries persistent HW capability and allocation metadata. Risks are packed bitfield assumptions, address-width handling via union aliasing, and stale capability limits if newer hardware exceeds the hardcoded maximum-resolution constants.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/core_status.h`
- Central status/error enum for DC operations plus stringification helpers.
- `enum dc_status` spans success, resource exhaustion, validation failures, clock/link/DSC failures, unsupported cases, and a negative catch-all `DC_ERROR_UNEXPECTED`. Also declares string helpers for status, pixel encoding, and color depth.
- Integration/risk notes: widely consumed across validation, resource acquisition, and HW programming APIs including `hw_sequencer_funcs` and `resource_funcs`. Risks are semantic overlap (`DC_FAIL_DP_LINK_BANDWIDTH` vs `DC_NO_DP_LINK_BANDWIDTH`) and external code depending on numeric values.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/core_types.h`
- The core topology/state model for the display stack. It defines resource pools, pipe/stream/plane linkage, bandwidth context storage, update flags, resource allocation bookkeeping, and the top-level mutable context `struct dc_state`.
- Important symbols: `struct resource_funcs`, `struct resource_pool`, `struct stream_resource`, `struct plane_resource`, `struct pipe_ctx`, `struct resource_context`, `struct bw_context`, `struct dc_state`, and `struct memory_qos`. `pipe_ctx` is the key per-pipe nexus holding stream/plane resources, DML/DML2 programming data, update flags, clock/pll/link config, ODM chains, and cursor/visual-confirm state.
- Integration/risk notes: this header is the structural hub tying together nearly every hardware abstraction (`hubp`, `dpp`, `opp`, `tg`, `dsc`, `audio`, `dccg`, `clk_mgr`, `hubbub`, DMUB, DML2). Risks are size/complexity, pervasive pointer coupling, stack-unsuitable subobjects noted in comments, and correctness hazards when `update_flags`, link-encoder assignment state, or block-sequence buffers are not kept synchronized.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/custom_float.h`
- Thin interface for converting `fixed31_32` values into a hardware-specific custom float encoding.
- Exposes one function, `convert_to_custom_float_format()`, and depends on `bw_fixed.h`, `hw_shared.h`, and `opp.h` for the custom float format definition.
- Integration/risk notes: likely used when programming registers that take packed floating-point fields rather than native integers. Study note: actual rounding/range behavior is entirely in the unseen implementation, so call sites must treat failures carefully.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dce_calcs.h`
- Legacy DCE bandwidth/watermark calculation interface and data model, using `bw_fixed`.
- Important symbols are `enum bw_calcs_version`, the large constants enum `bw_defines`, immutable inputs `struct bw_calcs_dceip` and `struct bw_calcs_vbios`, the huge scratch/result carrier `struct bw_calcs_data`, and entry points `bw_calcs_init()` / `bw_calcs()`.
- Integration/risk notes: ties into `pipe_ctx`, `dc_state`, and `dce_bw_output`; comments point to spreadsheet-originated formulas. Risks are the enormous mutable calculation state, opaque enum-driven modes, and maintenance burden from spreadsheet-to-code translation where units and invariants are easy to break.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dcn_calc_math.h`
- Small math helper API for DCN bandwidth code using `float`/`double`.
- Declares basic numeric helpers (`mod`, min/max, floor/ceil, pow/log, fabs) with DCN-specific naming.
- Integration/risk notes: likely substitutes for generic math in environments where kernel code cannot use libc math directly. Study note: because only declarations are shown, precision/NaN/domain behavior is not visible and should be verified in implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dcn_calcs.h`
- DCN-era bandwidth/clock/watermark calculation interface, centered around DML and a very large float-based working set.
- Key structures are `struct dcn_bw_internal_vars`, `struct dcn_soc_bounding_box`, `struct dcn_ip_params`, plus APIs like `dcn_validate_bandwidth()`, `dcn_get_soc_clks()`, PPLIB sync/update helpers, and `swizzle_mode_to_macro_tile_size()`. Defaults are exposed via `dcn10_soc_defaults` and `dcn10_ip_defaults`.
- Integration/risk notes: consumed through `dc_state.dcn_bw_vars` and `bw_context`; depends on `display_mode_lib.h`. Risks are extreme state size, many unit-sensitive float fields, and duplicated/near-duplicated members that make regression-prone manual updates likely.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/abm.h`
- Hardware abstraction for ABM/adaptive backlight management.
- `struct abm` carries `ctx`, function table, and `dmcu_is_running`; `abm_funcs` covers init, level changes, immediate disable, pipe binding, PWM backlight programming, pause, save/restore, and an extended `set_pipe_ex`.
- Integration/risk notes: linked from `resource_pool` and HW sequencer ABM steps. Risks are panel/OTG/power-sequence coupling and the fixed-point-ish `backlight_pwm_u16_16` contract, which callers must scale correctly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/audio.h`
- Audio block abstraction for HDMI/DP audio endpoint control.
- `audio_funcs` handles endpoint validation, init, AZ enable/disable/configure, HBR disable, DTO setup, and destruction; `struct audio` stores instance id, enable state, context, and vtable.
- Integration/risk notes: used from `resource_pool.audios` and per-stream `stream_resource.audio`. Risks are signal/pll/CRTC synchronization bugs because configuration spans display timing and link properties.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/aux_engine.h`
- Low-level AUX/I2C-over-AUX engine abstraction for DDC/DPCD transactions.
- Important types are transaction request/payload/status enums, `struct aux_engine`, read/write command contexts with retry accounting, and `aux_engine_funcs` for acquire/configure/submit/reply/status/release flows.
- Integration/risk notes: sits under DDC services and link management. Risks are retry-state complexity, HPD disconnect races, mixed AUX vs I2C address-space semantics, and many failure modes that higher layers must map correctly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/clk_mgr.h`
- Public clock manager abstraction plus generic clock/bandwidth tables and watermark programming structures.
- Key pieces are clock-type enums, `clk_limit_table`, `wm_table`, `clk_bw_params`, ASIC-specific register snapshot structs (`dcn3_clk_internal`, `dcn42_clk_internal`, etc.), `clk_mgr_funcs`, and `struct clk_mgr` with cached clocks, boot snapshot, BW params, and PMFW watermark ranges.
- Integration/risk notes: central to DC power/performance policy; consumed by `dc_state`, bandwidth validation, and hardware sequencing. Risks are many unit systems (`MHz`, `kHz`, `mts`, microseconds), overlapping public constants, and firmware interaction contracts embedded in function-pointer behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/clk_mgr_internal.h`
- Private/internal support for `clk_mgr`, mostly register/mask macro scaffolding and internal state.
- Important symbols are dentist divider enums, large register-list macros for ASIC families, `struct clk_mgr_registers`, `clk_mgr_shift`, `clk_mgr_mask`, `struct clk_mgr_internal`, internal helpers `should_set_clock()`, `should_update_pstate_support()`, `khz_to_mhz_*()`, and display/plane counting helpers.
- Integration/risk notes: strongly coupled to register headers and ASIC variants; `TO_CLK_MGR_INTERNAL()` shows inheritance-by-embedding from public `clk_mgr`. Risks are macro complexity, register-list skew across generations, and silent bugs if masks/shifts diverge from hardware definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/cursor_reg_cache.h`
- Defines cached register-layout mirrors for HUBP/DPP cursor programming.
- Important symbols are packed unions like `reg_cursor_control_cfg`, `reg_cur0_control_cfg`, and aggregate caches `cursor_position_cache_hubp`, `cursor_attribute_cache_hubp`, `cursor_position_cache_dpp`, `cursor_attribute_cache_dpp`, plus `cursor_rect` and `cursor_attributes_cfg`.
- Integration/risk notes: embedded in `hubp` and `dpp` runtime structs to cache programmed cursor state. Risks are bitfield layout/compiler assumptions and hardcoded field widths that must match register definitions exactly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dccg.h`
- Declares the display clock-generation/gating abstraction for DP/HDMI/DSC/DPP/root-clock control.
- Key items are enums for stream/PHY clock sources and pixel-rate division, DTO parameter structs, large register-dump structs (`dcn_dccg_reg_state`), `struct dccg`, and `dccg_funcs` covering DTO programming, clock gating, DSC enable/disable, symclk/physymclk routing, valid-pixel-rate setup, and register-state capture.
- Integration/risk notes: referenced from `resource_pool`, HWSS block steps, and clock manager flows. Risks are high hardware coupling, multiple clock domains per pipe, and ordering sensitivity between DTO/root-clock/pixel-rate operations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dchubbub.h`
- Public abstraction for the shared DCHUBBUB block, which manages memory interface arbitration, VM, watermarks, DET/compbuf partitioning, self-refresh, and performance monitoring.
- Important structures are watermark/page-table/address config types, `struct dcn_hubbub_state`, `struct dcn_hubbub_reg_state`, latency/perf structs, and the broad `hubbub_funcs` vtable including watermark programming, self-refresh control, DET/compbuf sizing, arbiter programming, VM init, perf counters, and QoS profile forcing.
- Integration/risk notes: single shared block in `resource_pool.hubbub`; used by bandwidth programming and HW sequencing. Risks are global side effects, safe-to-lower sequencing requirements, and tension between per-pipe DET allocation and shared compbuf/arbiter state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dio.h`
- Minimal abstraction for DIO memory-power control.
- Only exposes `dio_funcs.mem_pwr_ctrl()` and `struct dio { funcs, ctx; }`.
- Integration/risk notes: `resource_pool` owns one `dio`; current surface area is intentionally tiny, so behavior is entirely implementation-defined elsewhere. The header’s value is mostly dependency inversion around low-power I2C/DIO memory behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dmcu.h`
- Abstraction for the display microcontroller unit used for PSR, firmware load/init, and a few sideband protocols.
- Key pieces are `enum dmcu_state`, `struct dmcu_version`, `struct dmcu`, and `dmcu_funcs` covering firmware load/init, PSR setup/state/wait-loop control, PHY lock/unlock, EDID/VSDB messaging, and optional secure-display CRC forwarding.
- Integration/risk notes: linked from `resource_pool.dmcu` and interacts with links and PSR contexts. Risks are firmware-state assumptions (`UNLOADED`/`LOADED_UNINITIALIZED`/`RUNNING`), side effects from cached wait-loop values, and compile-time feature splits under `CONFIG_DRM_AMD_SECURE_DISPLAY`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dpp.h`
- Major per-pipe processing abstraction for the DCN Display Pipe and Plane block: scaling, color management, LUTs, CSC, cursor compositing, and histogram support.
- Important symbols are `struct dpp`, static `dpp_input_csc_matrix[]`, color/keyer helper structs, state/reg dump structs, and the large `dpp_funcs` vtable spanning degamma/regamma/shaper/3DLUT/blend LUT programming, scaler setup, cursor handling, CSC, histogram, deferred updates, and reset/clock control.
- Integration/risk notes: each `pipe_ctx.plane_res.dpp` uses this API; the struct caches runtime cursor and LUT state. Risks are broad feature surface, many color-space/matrix modes, and deferred-write behavior (`union defer_reg_writes`) that can hide ordering bugs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dwb.h`
- Writeback/DWBC abstraction for capturing display output into memory, with scaler, CSC, OGAM, stereo, warmup, and MCIF integration.
- Important pieces are source/pipe/version enums, HDR metadata and display-setting structs, `struct dwb_caps`, `struct dwbc`, and `dwbc_funcs` for enable/disable/update, scaler/stereo/new-content control, warmup, MCIF line query, optional output CSC/OGAM programming, timestamps, and status queries.
- Integration/risk notes: connected to `resource_pool.dwbc[]`, `mcif_wb`, and HWSS writeback steps. Risks are feature skew across DWB versions, compile-time feature gates (`CONFIG_DRM_AMD_DC_FP`), and many mode fields whose legal combinations are not encoded in the types.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/gpio.h`
- Basic GPIO object definition for DAL/DC hardware pins.
- `struct gpio` stores owning service, concrete `hw_gpio_pin`, logical id, enable index, mode, optional VBIOS-defined output state, and a tagged union of DDC/generic/HPD hardware wrappers. The commented-out `gpio_funcs` block suggests older or deferred factory/translation APIs.
- Integration/risk notes: this is a data-model header rather than an active interface header. Risks are mode/container mismatches and reliance on external allocation/dispatch discipline since the type itself does not enforce which union arm is valid.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hubp.h`
- Public abstraction for HUBP, the per-pipe fetch/format/viewport/cursor front-end of DCN.
- Important symbols are cursor and 3DLUT-related enums, `struct hubp`, `struct surface_flip_registers`, and the large `hubp_funcs` vtable for DLG/TTU/RQ setup, VM/PTE programming, surface config/flip, blanking, cursor, disconnect/reset/init, DMData, triple-buffer/GSL control, pstate/MALL/subVP handling, mcache programming, 3DLUT fast-load, and diagnostics like read-line/DET-error queries.
- Integration/risk notes: each `pipe_ctx.plane_res.hubp` is central to plane enable/update sequencing and interacts heavily with `hubbub`, `dpp`, `timing_generator`, DML2 register sets, and HWSS block sequences. Risks are sequencing sensitivity around flips/blanking/pstate locks, complex cursor state, and per-format/tiling/VM coupling hidden behind this large interface.
