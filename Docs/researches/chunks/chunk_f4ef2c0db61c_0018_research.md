# Chunk Research: chunk_f4ef2c0db61c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 42196-44550

## Scope

This chunk is a generated DCN 3.1.2 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable logic. The range starts in the tail of the `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` mask set, then covers complete or near-complete register-mask families for DP AUX1 through DP AUX4, DC I2C/DDC control, DIO miscellaneous control, DC performance monitor 18, and the beginning of DCIO/UNIPHY routing masks.

The visible range contains 2,183 `#define` lines: 1,092 `__SHIFT` definitions and 1,091 `_MASK` definitions. The one-extra shift/mask imbalance is due to the first two lines being continuation masks from a register whose shift definitions are in the previous chunk.

## APIs And Data Defined

The exported interface is the generated hardware-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, generally as a 32-bit literal with an `L` suffix.

The first visible lines finish `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS`, then define `DP_AUX0_AUX_GTC_SYNC_STATUS` and `DP_AUX0_AUX_PHY_WAKE_CNTL`. These expose AUX0 GTC sync completion/request/error status bits and PHY wake handshake bits.

The `dce_dc_dio_dp_aux1_dispdec` through `dce_dc_dio_dp_aux4_dispdec` blocks are repeated per-AUX-channel definitions. For each of AUX1, AUX2, AUX3, and AUX4, this chunk defines:

- `AUX_CONTROL` enable, reset, low-speed read, HPD-disconnect ignore, mode-detect, HPD selection, impedance-calibration request, test-mode, deglitch, and spare bits.
- `AUX_SW_CONTROL` software transaction launch, low-speed read trigger, start delay, and write-byte count fields.
- `AUX_ARB_CONTROL` priority, register-control status, no-queued-go bits, and software/DMCU register ownership request/done bits. Some request and pending-request names intentionally alias the same shift and mask.
- `AUX_INTERRUPT_CONTROL` software done, low-speed done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS` done/request bits plus timeout, overflow, HPD disconnect, partial byte, non-AUX mode, receive framing/sync errors, reply byte count, arbitration status, CP IRQ, update, and update-ack bits.
- `AUX_SW_DATA` and `AUX_LS_DATA` byte-buffer data and index fields, including software data read/write and auto-increment-disable control.
- `AUX_DPHY_*` TX reference, TX timing, RX timing, TX status, and RX status fields for AUX physical-layer timing, rate, symbol period, detection windows, thresholds, and state readback.
- `AUX_GTC_SYNC_*` control, error threshold, controller status, transaction status, and PHY wake fields for global-time-code synchronization over AUX.

The `dce_dc_dio_dout_i2c_dispdec` block defines DC I2C/DDC control macros. It covers global I2C command/reset/DDC selection/transaction-count control, software vs DMCU arbitration, interrupts for software done and DDC1-DDC6/DDCVGA hardware done, software transfer status, per-DDC hardware EDID-detect state, DDC1-DDC5 speed/setup timing and enable fields, four transaction descriptors, data-buffer indexing, EDID detect control, and DDC read-request interrupt status/ack/mask bits.

The `dce_dc_dio_dio_misc_dispdec` block defines miscellaneous DIO state and control fields: scratch registers 0-7, memory power status/control for I2C and DP link memories, DIO and DIG clock gate controls, power-management reset/busy bits, DIG frontend/backend soft resets for DIGA-DIGG, AFMT/TMDS/SYMCLK gating controls, HDMI RX status timer control, generic interrupt message/clear fields, and DIO link A-F encoder-type/HPO HDMI/HPO DP selection fields.

The `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` block defines `DC_PERFMON18_*` masks for one display performance-monitor instance: counter event selection, current-value selection, increment/run/interrupt/clear modes, state selection for eight counters, global perfmon control, run-enable start/stop selection, interrupt status/ack for eight counters, high/low current-value fields, and high/low threshold/readback fields.

The final `dce_dc_dcio_dcio_dispdec` portion begins DCIO-level definitions. It includes generic clock-output selectors `DC_GENERICA` and `DC_GENERICB`, DCIO/ref-clock control, and UNIPHY A/B/C link control and channel crossbar routing fields. The `UNIPHYC_CHANNEL_XBAR_CNTL` group is cut off by the end of the requested range.

## Control Flow

There is no direct runtime control flow. The chunk supplies compile-time constants that downstream AMD display code expands through register access helpers.

The implied consumer flow is:

1. DCN 3.1.2 display code includes this generated shift/mask header with the matching register-offset header.
2. Register list macros or hand-written register helpers bind address, shift, and mask names into register-access structs.
3. Runtime code uses helper operations such as register read, write, update, get, set, poll, interrupt-ack, and field extraction.
4. These constants determine which bits are written, read, masked, shifted, or acknowledged in memory-mapped display hardware registers.

For AUX and I2C/DDC paths, the implied runtime sequence is hardware transaction programming: select ownership/arbitration, write control/data/transaction fields, trigger a go bit, poll done/error/status fields, and acknowledge interrupts. For DIO clocks, resets, link routing, and memory-power fields, runtime code uses these masks as low-level control points during display link bring-up, teardown, power management, and diagnostics. For perfmon fields, the consumer configures counter events, run modes, interrupts, and reads counter values.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. State effects occur only when external driver code uses them against hardware registers.

The visible constants describe hardware state for:

- AUX channel enable/reset, transaction launch, register arbitration, low-speed updates, data FIFO/index access, PHY timing/status, GTC sync lock/error status, and PHY wake handshakes.
- AUX error and status accounting for timeouts, overflows, HPD disconnects, invalid receive framing, invalid sync/start/stop symbols, NACKs, reply byte counts, CP IRQs, and update acknowledgements.
- I2C/DDC software and hardware transactions, EDID detection, read-request interrupts, NACK reporting, abort/timeout/overflow status, per-DDC timing/setup, and DDC source selection.
- DIO scratch state, memory light-sleep controls, clock-gating overrides, DIG soft resets, HDMI status timer interrupts, generic interrupt messaging, and link-to-encoder routing.
- DC performance monitor event selection, counter run state, interrupt status/ack, and counter/threshold data registers.
- DCIO generic output routing, reference clock selection, and initial UNIPHY link lane invert/crossbar fields.

If a constant is wrong, the header itself will still compile. The failure would appear as incorrect hardware programming: wrong AUX/I2C transaction status checks, missed or spurious interrupts, stuck acknowledgements, broken EDID/DDC reads, invalid link encoder routing, incorrect clock/reset control, bad power-management behavior, or corrupted performance-monitor readings.

## Dependencies

This chunk depends on the rest of the generated header and companion register-offset headers:

- The include guard, generation metadata, and earlier DP_AUX0 definitions are outside this range.
- Register address macros are not defined here; this file only supplies field shifts and masks.
- AMD display code depends on exact generated macro names. Register-list and field-list macros combine these names with offsets to initialize per-IP register structs.
- The field meanings, reset values, access types, and side effects are defined by the ASIC register database or hardware specification, not by this header slice.
- Consumers must use the matching DCN 3.1.2 offset/mask pair. Similar macro names exist in other DCN generations but may have different register availability or bit layouts.

No functions, structs, enums, inline helpers, or linkable symbols are introduced in this range. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- Boundary risk: the chunk starts inside `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` and ends inside `UNIPHYC_CHANNEL_XBAR_CNTL`, so neither boundary register group is complete in this report.
- Mask/shift alignment is the main invariant. Each mask must cover the bit field implied by its shift and width; the generated header provides no runtime validation.
- Repeated AUX1-AUX4 blocks are mechanically similar. Copy/generation drift in a single instance could compile cleanly while only one physical AUX channel misbehaves.
- Some field aliases are intentional, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same bit, and the corresponding DMCU aliases. Consumers may treat those aliases as semantic states for the same hardware bit.
- Interrupt/status/ack/mask naming is dense. Misusing an `_ACK_MASK`, `_INT_MASK`, or `_MASK_MASK` field could clear the wrong event, leave an event latched, or mask a required interrupt.
- AUX and I2C/DDC fields interact with physical link discovery and display identification. Incorrect bit positions can cause EDID read failures, AUX timeout handling errors, HPD disconnect handling errors, or link-training failures that are hard to trace back to a macro mismatch.
- Clock-gate, reset, light-sleep, and UNIPHY routing fields are low-level bring-up controls. Wrong values may affect multiple display links or produce generation-specific regressions.
- Full-width scratch/data/counter masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require consumers to preserve intended integer widths and avoid signed-shift assumptions.

## Unresolved Cross-Chunk References

- Lines before 42196 contain the start of `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` and likely the rest of the AUX0 register family.
- Lines after 44550 continue `UNIPHYC_CHANNEL_XBAR_CNTL` and the remaining DCIO/UNIPHY register definitions.
- The matching DCN 3.1.2 register offset header is required to map these masks and shifts to hardware addresses.
- Runtime users in AMD display link encoder, AUX, GPIO/DDC, I2C, interrupt, resource, power-management, and performance-monitor code are outside this chunk.
- The hardware register database or generator that proves field widths, access semantics, reset values, and side effects is not visible in the requested range.
