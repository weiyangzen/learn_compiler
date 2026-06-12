# Chunk Research: chunk_0876d6a958a0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 7909-11518

## Scope

This chunk is a middle slice of the generated AMD DCE 11.2 shift/mask header. It contains only C preprocessor `#define` constants for register field masks and bit shifts; it has no functions, structs, variables, inline helpers, or executable logic.

The requested range starts inside the `DMCU_INTERRUPT_STATUS` field family, after earlier DMCU interrupt fields already appeared in a previous chunk. It ends inside the color-management prescale fields at `PRESCALE_VALUES_B__PRESCALE_BIAS_B__SHIFT`, before the corresponding blue scale field and later color-management/output-processing definitions. The range is therefore not a complete logical header section by itself.

## APIs And Data Defined

The public API surface is macro-only. Each field is exposed as paired constants in the generated form:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These macros are intended to be combined with DCE 11.2 register address macros from companion generated headers and AMDGPU register access helpers. Major register domains visible in this chunk are:

- DMCU interrupt routing and status: `DMCU_INTERRUPT_STATUS`, `_STATUS_1`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL` cover ABM readiness/update interrupts, SCP/MCP/internal microcontroller interrupts, DSI/DCFE/DCFEV power-up and power-down events, static-screen events, vblank events, and generic DMCU interrupt bits.
- DMCU scratch, counters, checksum, clock gating, and communication ports: `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, `DMCU_UC_CLK_GATING_CNTL`, `MASTER_COMM_*`, and `SLAVE_COMM_*` define host-to-DMCU and DMCU-to-host byte lanes, command registers, interrupt request bits, and message-in-progress state.
- DMCU and DCE performance-monitor interrupts: `DMCU_PERFMON_INTERRUPT_STATUS1..5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1..5`, and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1..5` define occurred/clear, enable, and XIRQ routing fields for DCI, DCO, DCCG, DCFE0..5, writeback, DCRX, DCCG_PERFMON2, and DCFEV0..1 performance counter interrupts plus counter-off interrupts.
- DPRX interrupt fields: `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` cover DisplayPort receiver stream, MSA, VBID, vertical interrupt, SDP, DPHY error threshold, lock/loss, AUX/I2C/CPU, and AUX timeout events for port 0/stream descriptors visible in this range.
- DisplayPort link, video, DPHY, secondary-data, and MST fields: `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_LINK_FRAMING_CNTL`, `DP_DPHY_*`, `DP_SEC_*`, `DP_MSE_*`, and DP debug/test macros describe link training state, pixel format/colorimetry, VBID/MSA timing, PHY training and CRC controls, secondary packet/audio timestamp controls, and MST stream allocation table fields.
- AUX channel fields: `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, `AUX_DPHY_*`, `AUX_GTC_SYNC_*`, and `DP_AUX_DEBUG_A..Q` describe software and link-service AUX transactions, arbitration between software and DMCU, done/ack/mask interrupts, reply counts, timeout/error status, DPHY timing/status, GTC synchronization thresholds and status, and debug windows.
- DVO output fields: `DVO_ENABLE`, `DVO_SOURCE_SELECT`, `DVO_OUTPUT`, `DVO_CONTROL`, `DVO_CRC_*`, `DVO_FIFO_ERROR_STATUS`, and DVO test/debug masks define digital video output enablement, source selection, clock/rate/channel/color/sync polarity controls, CRC controls/results, and FIFO error calibration/ack state.
- Frame buffer compression fields: `FBC_CNTL`, `FBC_START_STOP_DELAY`, `FBC_COMP_CNTL`, `FBC_COMP_MODE`, `FBC_DEBUG*`, `FBC_IND_LUT0..15`, `FBC_CSM_REGION_OFFSET_*`, `FBC_CLIENT_REGION_MASK`, `FBC_DEBUG_CSR*`, `FBC_MISC`, `FBC_STATUS`, `FBC_ALPHA_*`, and FBC test/debug macros define compression enable/source/modes, supported compression depths, debug/indirection tables, memory-region offsets, error handling, alpha handling, and decompressor force/reset controls.
- Formatter fields: `FMT_CLAMP_*`, `FMT_DYNAMIC_EXP_CNTL`, `FMT_CONTROL`, `FMT_BIT_DEPTH_CONTROL`, `FMT_DITHER_RAND_*`, `FMT_CRC_*`, `FMT_DEBUG*`, and FMT test/debug macros describe clamp ranges and formats, dynamic expansion, pixel encoding/subsampling, truncation, spatial and temporal dithering, random seeds/offsets, CRC configuration/signatures, side-by-side stereo, 4:2:0 timing, and debug selectors.
- Line-buffer, memory viewport, and multiview fields: `LB_*`, `LBV_*`, `MVP_*`, and `DC_MVP_LB_CONTROL` describe data format, memory control and size, desktop height, vline/vblank interrupt/status, sync reset, keyer colors, buffer level/urgency/status, AFR flip control, multiview FIFO/control/CRC/debug, and chroma-specific LBV counters.
- Scaler fields: `SCL_*`, viewport/overscan macros, and `SCLV_*` define coefficient RAM selection/data, scaler mode/taps/control, replicate and automatic ratio controls, horizontal/vertical filter ratios and initial phases, round offsets, update locking/completion, sharpness, ALU control, coefficient RAM conflict status, viewport coordinates/sizes, overscan, mode-change detection, and debug/test fields. `SCLV_*` mirrors this for the video/chroma scaler path with additional chroma ratio/init/viewport fields.
- Color-management input fields at the end of the chunk: `COL_MAN_UPDATE`, `COL_MAN_INPUT_CSC_CONTROL`, `INPUT_CSC_*_A`, `INPUT_CSC_*_B`, `PRESCALE_CONTROL`, and partial `PRESCALE_VALUES_*` define update lock/pending/taken state, input color-space conversion mode/type, A and B input CSC matrix coefficients, and prescale bias/scale components.

## Control Flow

There is no runtime control flow in this chunk. The only operation is compile-time macro definition.

Runtime control flow is external. Display driver code includes this header, selects matching register address and mask/shift macros, then performs read-modify-write, poll, set, clear, and wait sequences through AMDGPU register access helpers. For example, DMCU interrupt paths can test an `*_OCCURRED_MASK` and clear the same bit with an `*_CLEAR_MASK`; AUX transaction code can start a software request, poll `AUX_SW_STATUS__AUX_SW_DONE`, and inspect timeout/overflow/reply-count fields; scaler and color-management code can lock updates, write ratios or matrix coefficients, then release or poll update completion. Those sequences are not present in the chunk.

The macro naming does encode some implicit state-machine interaction:

- Many interrupt status registers pair `*_INT_OCCURRED` with `*_INT_CLEAR` on the same bit position.
- Many enable/routing registers have the same field layout as their corresponding status register, allowing code to enable, route, and clear one event family consistently.
- Update registers such as `SCL_UPDATE`, `SCLV_UPDATE`, and `COL_MAN_UPDATE` expose pending/taken/lock bits that external code must sequence correctly around multi-register programming.
- AUX and GTC fields expose request/done/status/error bits that external transaction logic must poll and acknowledge.

## State And Data Effects

The macros themselves allocate no storage and have no side effects. When used by driver code, they describe direct access to DCE hardware state:

- Interrupt state: DMCU, performance-monitor, DPRX, AUX, vblank, static-screen, DCFE/DCFEV power, and FIFO/status interrupt fields can be enabled, routed to the microcontroller, routed to XIRQ, observed, and cleared.
- Microcontroller communication state: DMCU scratch, host/master and slave communication registers, interrupt bits, and in-progress flags form a shared command/data mailbox between host code and display microcontroller firmware.
- Link and AUX state: DP link training, DPHY symbols/scrambling/CRC, secondary packets, MST allocation, AUX arbitration, AUX DPHY timing, and GTC sync fields model live display link and sideband transaction state.
- Display pipeline state: DVO output controls, FBC compression/decompression, FMT clamp/dither/CRC, LB/LBV memory and vline/vblank tracking, MVP multiview state, SCL/SCLV scaling ratios/viewports/taps, and input CSC/prescale coefficients directly affect visible scanout, color, timing, compression, and debug behavior.
- Diagnostic state: test debug index/data registers, performance monitor interrupts, CRC signatures, FIFO status, AUX debug windows, scaler conflict status, and FBC debug CSR fields expose debug and instrumentation surfaces that can influence or report hardware internals.

## Dependencies

- The include guard, license banner, and earlier DCE 11.2 definitions are outside this chunk. This slice assumes the surrounding header context from `dce_11_2_sh_mask.h`.
- Register address macros are not defined here. Consumers need matching DCE 11.2 address headers, typically `dce_11_2_d.h` or related generated `*_d.h` files, to pair a register address with these field masks and shifts.
- Consumers depend on kernel/AMDGPU register access helpers and field helper macros outside this file, such as raw `RREG32`/`WREG32` paths and display-engine helper code that builds read-modify-write values from mask/shift pairs.
- The generated names correspond to AMD DCE 11.2 hardware blocks. Correct use depends on display topology and ASIC-specific instance routing outside the header, especially for replicated DCFE, DCFEV, DP/AUX, LB/LBV, SCL/SCLV, and pipe-related blocks.
- Legal values for enumerated fields are mostly not defined in this chunk. Names reveal field purpose, but not all value encodings for pixel formats, colorimetry, dither modes, scaler modes, tap counts, AUX state values, link rates, or color-space conversion modes.
- Adjacent chunks are needed to complete partial field families at both boundaries.

## Risks And Invariants

- Mask/shift pairs must remain consistent. A correct mask with an incorrect shift, or vice versa, silently writes or decodes the wrong hardware bitfield.
- Many fields intentionally reuse the same bit for status and write-one-to-clear semantics, for example `*_INT_OCCURRED` and `*_INT_CLEAR`. Treating these as independent fields can clear events accidentally.
- Families are highly repetitive across counters, pipes, lanes, DCFE instances, and debug windows. Copy/paste or generated-data drift can produce off-by-one bit positions that are hard to detect in review.
- Interrupt enable/routing registers mirror status layouts. If software enables a bit from one family using a mask from a similarly named but different family, interrupts can be missed, misrouted, or repeatedly asserted.
- AUX, DPHY, DP link-training, MST, scaler update, color-management update, and FBC control fields affect hardware state machines. Incorrect sequencing can cause failed AUX transactions, bad link training, visible corruption, stale coefficients, CRC mismatches, underflow/fifo errors, or display hangs.
- Several debug/test/force fields are not passive observations. Examples include FBC force/reset/decompressor controls, AUX test/debug writes, DVO FIFO recalibration, scaler coefficient RAM writes, and DP PHY test/training controls.
- The chunk boundary is itself a risk for automated analysis: line 7909 starts after `DMCU_INTERRUPT_STATUS` already began, and line 11518 stops before `PRESCALE_VALUES_B` is complete.

## Unresolved Cross-Chunk References

- Earlier chunks define the start of `DMCU_INTERRUPT_STATUS`, including the fields before `DCPG_IHC_DCFE1_POWER_UP_INT_OCCURRED`, plus the file header and include guard.
- Later chunks complete the prescale blue component fields and continue through remaining color-management/output-processing register masks for this DCE 11.2 header.
- Companion address definitions for every register named here are outside this chunk.
- Driver call sites that program DMCU mailboxes, handle DMCU/DPRX/perfmon/AUX interrupts, perform DP link/AUX transactions, configure FBC/FMT/LB/MVP/SCL/SCLV, and load input CSC/prescale values are outside this generated mask file.
- Hardware value tables and sequencing rules for enumerated fields, clear-on-write fields, update locks, and debug/test registers are not visible in the mask/shift definitions alone.
