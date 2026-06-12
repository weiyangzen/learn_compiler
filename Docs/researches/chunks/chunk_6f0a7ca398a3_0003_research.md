# Chunk Research: chunk_6f0a7ca398a3_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 4920-7311

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header region. It exposes C preprocessor constants only: each register field has a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, runtime branches, or direct register accesses in this slice. The practical API is the macro namespace consumed by AMDGPU/DC register access helpers elsewhere.

## APIs and Register Groups

- `DC_GPU_TIMER_*` at lines 4920-4939 and 5799-5860:
  - The chunk begins inside `DC_GPU_TIMER_START_POSITION_VSTARTUP`, defining later display pipe fields and masks for D5/D6 plus D1-D6 masks.
  - `DC_GPU_TIMER_READ` exposes a full 32-bit timer read field.
  - `DC_GPU_TIMER_READ_CNTL` exposes `DC_GPU_TIMER_READ_SELECT` plus per-pipe D1-D6 `VSYNC_NOM` start-position fields.
  - Later timer-position registers define D1-D6 or D1-D8 packed 3-bit fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.

- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE22` at lines 4944-5798:
  - Defines a chained interrupt status bitmap API. The first status register reports OPTC/OTG1 events, DIGA DisplayPort events, HPD1/AUX1, DACA autodetect, RBBMIF timeout, DC I2C, DMCU, and ABM1 events.
  - Most `DISP_INTERRUPT_STATUS_CONTINUE*` registers reserve bit 31 as the link to the next continuation register, using fields such as `DISP_INTERRUPT_STATUS_CONTINUE2`.
  - Continue registers cover OPTC/OTG2-6, DIGB-DIGF, HPD/AUX2-6, external timing sync, vertical interrupts, WBSCL host conflict/data overflow, MCIF CWB/DWB IHIF, AUX GTC sync, DCCG/DMU/ODM/DWB/HUBP/HUBBUB/MMHUBBUB/AZ perfmon interrupts, HUBP flip-away, DCIO DPCS errors, DCPG power up/down domains, AZ audio endpoint changes, DIGG/DIGH, OTG CPU SS/V_UPDATE/GSL/VSTARTUP/VREADY, DOUT/DDC I2C completion/read requests, ABM0, and OTG V_UPDATE_NO_LOCK.

- `CNV0_*` and `CNV1_*` writeback converter blocks at lines 5861-6045 and 6324-6508:
  - `WB_ENABLE`, `WB_SOFT_RESET`, and `WB_EC_CONFIG` control enable/reset, clock gating, test clock selection, line-buffer/LUT low-power controls, and memory power-state fields.
  - `CNV_MODE` controls frame-capture rate/enable, crop enable, stereo/interlace modes, eye selection, field order, split mode, and new-content indication.
  - Window/source size registers pack X/Y, width/height, and source dimensions.
  - `CNV_UPDATE` provides pending/taken/lock fields.
  - CSC registers define bypass, matrix coefficients C11-C34, round offsets, and per-channel clamp upper/lower fields.
  - Test registers expose CRC enable/continuous/data-enable-only controls plus RGB CRC mask/signature fields.
  - Input selection chooses source and pipe.
  - Warm-up mode fields cover width, height, GMC warm-up enable, data value, and mode.

- `WBSCL0_*` and `WBSCL1_*` writeback scaler blocks at lines 6046-6185 and 6509-6648:
  - Coefficient RAM selection/data macros expose tap-pair index, phase, filter type, even/odd tap coefficients, and coefficient enable bits.
  - Mode/tap/destination/scale/init macros configure scaler mode, Y/RGB and CbCr tap counts, output size, horizontal/vertical ratios, and fractional/integer filter initialization.
  - Round, clamp, and outside-pixel strategy macros define output bounds and black-color substitution.
  - Overflow and coefficient RAM conflict status fields follow a flag/ack/mask/int-status/int-type pattern.
  - CRC test registers and MCIF backpressure counters are also exposed.
  - `WBSCL*_RAM_SHUTDOWN` selects scaler RAM shutdown behavior.

- `DC_PERFMON3_*` and `DC_PERFMON4_*` at lines 6186-6323 and 6649-6786:
  - Performance counter control fields select events, counted value source/type, increment mode, hardware control, run-enable mode, counter-off behavior, restart, interrupt enable, active status, and counter selector.
  - Counter state registers pack state/selector pairs for counters 0-7.
  - Perfmon control fields define perfmon state, report count, counter-off logic, interrupt enable/status/ack/type, clock enable, and run-enable start/stop selectors.
  - Value and readout macros expose low/high counter values and read selector fields.

- `MCIF_WB0_*` and partial `MCIF_WB1_*` at lines 6787-7311:
  - `MCIF_WB0_MCIF_WB_BUFMGR_SW_CONTROL` exposes buffer-manager enable, dual-size request, SW interrupt enable/ack, slice/overrun interrupt enables, SW lock, VMID, and address-fence enable.
  - Buffer-manager status exposes VCE/SW interrupt status, overrun status, current/next buffer, dual-size status, buftag, and current line fields.
  - Four buffer status pairs expose active, SW/VCE locked, overflow, disable, mode, buftag, next buffer, field, current line, long/short line error, frame-length error, new-content, color-depth, and Y/C overrun fields.
  - Address registers expose full 32-bit Y/C buffer addresses and 18-bit Y/C offsets for buffers 1-4 in WB0.
  - VCE control, NB pstate watermark/control, MCIF watermark, clock-gater override, warm-up pitch, self-refresh, multi-level QoS, luma size, and chroma size fields are defined for WB0.
  - WB1 starts with the same buffer-manager, pitch, buffer status, arbitration, SCLK-change, and buffer 1 address pattern; the chunk ends immediately after the `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y` comment, before its field macros.

## Control Flow

There is no executable control flow. The only control-flow-like structure is the interrupt continuation chain: bit 31 in `DISP_INTERRUPT_STATUS` and many `DISP_INTERRUPT_STATUS_CONTINUE*` registers indicates that another continuation status register should be consulted. Consumers must follow this hardware bitmap chain externally.

Update/ack idioms are visible but not implemented here:

- `CNV*_CNV_UPDATE` uses pending/taken/lock fields.
- WBSCL overflow/conflict status uses flag/ack/mask/int-status/int-type fields.
- Perfmon interrupt fields use status/ack bits.
- MCIF buffer-manager and VCE control expose interrupt enable/ack/status fields.

## State Model

The chunk models hardware state for display timing, interrupt status, writeback conversion/scaling, performance monitoring, and MCIF writeback memory buffers. State is encoded as packed bitfields in 32-bit registers. Repeated blocks use instance suffixes (`0`, `1`, `3`, `4`) and pipe/channel suffixes (`D1`-`D8`, `OTG1`-`OTG6`, `DIGA`-`DIGH`, `HPD1`-`HPD6`, `AUX1`-`AUX6`) rather than C types.

Important state categories include enable/reset bits, clock/power-gating fields, crop/source/destination geometry, CSC coefficients/clamps, CRC signatures, scaler coefficients and ratios, interrupt flags/acks/masks, performance counter state and values, buffer ownership/locks, current line counters, buffer addresses, memory pstate/self-refresh policy, and QoS/watermark values.

## Dependencies

This chunk depends on surrounding generated register headers for the actual register addresses and for adjacent fields not present in the line range. The macros here are intended to be paired with AMDGPU/DC register access helpers that combine a register address, field shift, and field mask. The visible address block comments identify hardware address spaces such as:

- `dce_dc_wb0_dispdec_cnv_dispdec`
- `dce_dc_wb0_dispdec_wbscl_dispdec`
- `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_wb1_dispdec_cnv_dispdec`
- `dce_dc_wb1_dispdec_wbscl_dispdec`
- `dce_dc_wb1_dispdec_wb_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mmhubbub_mcif_wb0_dispdec`
- `dce_dc_mmhubbub_mcif_wb1_dispdec`

## Risks

- The chunk starts and ends mid-register family. A report or generator that treats this chunk as a complete register map would miss the beginning of `DC_GPU_TIMER_START_POSITION_VSTARTUP` and the rest of `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y`.
- The macros are dense and mechanically named; typo-like names appear to be part of the generated hardware contract, such as `GENERITE`, `OCCURED`, and `REUEST`. Consumers may rely on these exact spellings.
- Several fields use names ending in `_MASK` as the field name itself, producing macro names like `...__MCIF_WB_CLI_WATERMARK_MASK_MASK`; this is expected in this style but easy to mishandle in text-based tooling.
- Interrupt continuation handling is external. If a consumer ignores bit 31 continuation fields, it can miss interrupts in later continuation registers.
- Repeated CNV/WBSCL/MCIF instances must keep instance-specific prefixes intact. Accidentally mixing `CNV0` with `CNV1`, `WBSCL0` with `WBSCL1`, or `MCIF_WB0` with `MCIF_WB1` would target the wrong hardware block.

## Unresolved Cross-Chunk References

- Lines 4920-4925 are a continuation of `DC_GPU_TIMER_START_POSITION_VSTARTUP`; its comment header and earlier D1-D4 shift definitions are outside this chunk.
- The source likely defines register address macros outside this chunk; only field shifts and masks are visible here.
- `DISP_INTERRUPT_STATUS` may have related enable/ack/status-clear registers elsewhere; this chunk only exposes status bit positions and masks.
- The `DC_PERFMON3` and `DC_PERFMON4` blocks imply perfmon instances 0-2 and possibly later instances in other chunks.
- The `CNV0/CNV1`, `WBSCL0/WBSCL1`, and `MCIF_WB0/MCIF_WB1` blocks are paired with writeback hardware behavior that is not defined here.
- Line 7311 introduces `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y`, but its shift/mask macros and the rest of WB1 buffer address/control fields continue into the next chunk.
