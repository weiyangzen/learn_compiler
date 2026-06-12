# Chunk Research: chunk_beba1d062519_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 15031-18695

## Scope

This chunk is the final slice of the DCE 11.2 shift/mask header. It contains 3,663 `#define` constants and the closing `#endif /* DCE_11_2_SH_MASK_H */`. The definitions expose hardware register field masks and bit shifts for AMD DCE 11.2 display, audio, writeback, interrupt, I2C, XDMA, PHY, PLL, and DisplayPort/HDMI transmitter blocks. There are no functions, structs, enums, or executable control-flow statements in this range.

The chunk starts mid-register-family with the last `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE` shift definition, so the matching mask and earlier Azalia definitions are outside this chunk. It ends with complete `DPCSTX_*` field definitions followed by the file-level include-guard terminator.

## APIs And Data Surface

The public API in this chunk is a preprocessor namespace of `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` constants. Callers combine these with register addresses from `dce_11_2_d.h`, for example `mmBLND_CONTROL`, `mmDC_I2C_CONTROL`, `mmXDMA_MSTR_CNTL`, `mmPPLL_UPDATE_CNTL`, and `mmDPCSTX_TX_CNTL`.

Major register families covered:

- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: tail of input audio pin control masks for multichannel input, channel allocation, input activity/status, infoframe fields, channel status, LPIB snapshot, and timer snapshot.
- `BLND_*` and `BLNDV_*`: blender control, stereo/alpha modes, update locking, underflow interrupt state/ack/mask, vertical update locking, register update status, and debug/test access. `BLNDV_*` mirrors the main blender set for the virtual pipe path.
- `WB_*` and `CNV_*`: writeback enable, clock/memory power control, converter capture mode, crop/source/window dimensions, CSC coefficients, round offsets, clamps, CRC/test/debug, input selection, soft reset, and warm-up controls.
- `DCFE_*` and `DCFEV_*`: display controller front-end clock gates, soft reset fields, memory power control/status, flush state, debug fields, and virtual front-end/DMIFV equivalents.
- `DC_HPD_*`: hot-plug-detect interrupt status/control, HPD control, fast-training control, and toggle filter timing.
- `DCO_*`, `DISP_INTERRUPT_STATUS*`, `FMT_MEMORY*_CONTROL`, `DPDBG_*`, and `DIG_SOFT_RESET*`: display core scratch registers, VCE control, chained display interrupt status registers through `CONTINUE10`, DCO memory/clock/power/reset/debug controls, formatter memory controls, DP debug interrupt fields, digital soft reset fields, stereosync, HDMI RX status timer, PSP interrupt/status clear, and generic interrupt message/clear fields.
- `DC_I2C_*` and `GENERIC_I2C_*`: DDC/I2C engine control, arbitration, interrupt control, software status, DDC1-DDC6 and VGA hardware status/speed/setup, transaction slots, data port, EDID detect, read-request interrupt decoding, and generic I2C pin selection/debug.
- `CRTCV_*`: virtual CRTC timing totals, blank/sync windows, control, start-line behavior, overscan/black colors, CRC controls/windows/data, and test debug fields.
- `XDMA_*`: XDMA client configuration, local surface tiling, interrupts, clock gating, memory power, status/debug, page controls, master/slave channel control, local/remote/cache address fields, urgent controls, NACK/status, latency/performance counters, and remote GPU address fields.
- `CMD_BUS_*`, `MARGIN_DEEMPH_*`, `TX_DISP_RFU*`, and `COMMON_*`: per-lane transmitter command bus, margin/de-emphasis, reserved-for-future-use lane registers, and common lane power/reset/impedance/control fields.
- `FREQ_CTRL*`, `BW_CTRL_*`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE*`, `DFT_OUT`, `PLL_WRAP_CNTRL*`, and `PPLL_*`: clock/PLL frequency control words, bandwidth, calibration, loop control, regulator configuration, observation/debug/DFT, wrapper control, pixel PLL refclk/clkout/postdiv/update/status fields.
- `COMP_EN_CTL` and `DPCSTX_*`: compensation/ZCAL controls, DPCS PHY reset, TX symbol clock controls, TX FIFO/link/PLL-update controls, CBUS delays/reset, register/TX FIFO error status and clear/mask fields, indexed/PLL update address/data ports, and DPCSTX debug/test access.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow role is that line 18695 closes the header guard opened earlier in the file. Functional control flow is supplied by users of these macros through register access helpers such as field read/write macros in AMD display and power-management code.

Several hardware protocols are implicit in the field names:

- Update-lock protocols: `BLND_UPDATE_LOCK`, `CNV_UPDATE_LOCK`, `PPLL_UPDATE_LOCK`, and related pending/taken/ready bits describe caller-managed sequencing around double-buffered or synchronized register updates.
- Interrupt protocols: status, ack/clear, and mask fields appear for blender underflow, display interrupt chains, HPD, DC I2C, generic I2C, DP debug, PSP/generic DCO, XDMA, and DPCSTX FIFO errors.
- Reset/clock protocols: `*_SOFT_RESET`, `*_CLOCK_ENABLE`, gate-disable, clock-on, and memory power-state fields expose ordering-sensitive controls that must be driven by higher-level driver code.
- Indexed access protocols: `DPCSTX_PLL_UPDATE_ADDR/DATA`, `DPCSTX_INDEX_MODE_ADDR/DATA`, and multiple `*_TEST_DEBUG_INDEX/DATA` pairs define address/data windows where callers must write an index before reading or writing data.

## State And Side Effects

The macros themselves have no storage or side effects. They describe mutable hardware state in memory-mapped or indexed registers. State categories visible in this chunk include:

- Display composition state: blender gain, mode, stereo polarity/type, alpha, feedthrough, update status, and virtual blender equivalents.
- Capture/writeback state: writeback enable, converter crop/source sizes, CSC matrix and clamps, CRC/test signatures, debug source selection, soft reset, and warm-up parameters.
- Power and clock state: DCO/DCFE/DCFEV/WB memory power modes and states, clock gating disable bits, active clock enables, PLL dividers, regulator power/reference fields, and lane power management.
- Event/interrupt state: chained display interrupt status continuation bits, HPD and AUX events, I2C events, underflows, read-request events, XDMA errors/status, DPCSTX FIFO errors, and PSP/generic interrupt messages.
- Link/PHY state: per-lane TX control, margin/de-emphasis, common resets/ZCAL, DPCSTX TX FIFO/link mode, CBUS delays, PLL update handshakes, and debug muxes.
- Data movement state: XDMA master/slave enables, surface base/pitch/tiling, remote GPU addresses, cache base, urgent thresholds, NACK accounting, latency/perf measurement, and channel start/dimensions.

## Dependencies

This header depends on consumers having the matching register address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`. The chunk only supplies field masks/shifts; it does not identify register offsets by itself.

Known direct includes of `dce_11_2_sh_mask.h` in this tree include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`

The broader AMD display stack uses generated register field tables and macros across ASIC families. Similar field names also appear in later DCN/DPCS headers, so consumers may rely on this naming convention when building register structs or `REG_UPDATE`/`REG_GET` helper tables.

## Risks

- Bitfield constants are hardware ABI. Any wrong mask or shift can silently program the wrong bit, which is especially risky for PLL, clock, reset, power, HPD/AUX/I2C, and DPCSTX link-training fields.
- This chunk begins with only the `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL7_ENABLE__MULTICHANNEL7_CHANNEL_ID__SHIFT` line; its corresponding mask is in a prior chunk. A merged report should avoid treating the Azalia multichannel7 register as fully defined here.
- The file closes at line 18695. Any generated insertion after this chunk without respecting the include guard would leave definitions outside `DCE_11_2_SH_MASK_H`.
- Several fields encode write-one-to-clear, ack, pending, lock, reset, or clock gate semantics in their names but not in type-safe APIs. Callers must know whether a bit is status-only, sticky, clear-on-write, or safe to modify through read-modify-write.
- Names such as `*_MASK_MASK` occur for fields whose field name itself includes `MASK` (for example interrupt-mask or CRC-mask fields). Tooling that strips suffixes naively can misidentify the field name.
- Some register families are repeated by pipe, lane, or continuation number. Generated code that assumes contiguous ordinal mapping must verify the address file and hardware docs, not only these field constants.

## Unresolved Cross-Chunk References

- Prior chunk needed for the beginning of the Azalia F2 input-pin control group, including the mask paired with the first shift at line 15031.
- Prior chunks needed for the start of the header guard, licensing block, and earlier DCE 11.2 register field families before `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`.
- Matching address definitions are outside this source file in `dce_11_2_d.h`; this chunk cannot resolve register offsets, indexed-vs-mmio access type, or per-instance address stride by itself.
- Consumer behavior is outside this chunk. In particular, correct sequencing for update locks, PLL update handshakes, I2C transactions, XDMA start/urgent controls, and DPCSTX indexed writes must be confirmed in driver code or hardware documentation.
