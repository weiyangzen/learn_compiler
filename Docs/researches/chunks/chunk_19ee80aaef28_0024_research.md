# Chunk Research: chunk_19ee80aaef28_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 51076-53428

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 register shift/mask header. It contains preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, or executable statements.

The range begins mid-register with masks for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29` and ends at the last mask for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`. It includes 2,353 source lines, with 2,218 `#define` lines: 1,107 visible `__SHIFT` definitions and 1,111 visible `_MASK` definitions. The four extra masks are from the opening partial register group whose corresponding shifts are before this chunk.

Major visible hardware areas are MPCC MCM LUT/memory power fields, OPP clock gating, OTG0-OTG3 timing/CRC/readback fields, DisplayPort and DIG instance fields for DP0-DP4/DIG0-DIG4, AFMT audio packet fields, DIO/DPIA muxing and clock controls, DC GPIO and power-sequencer drive fields, DSCC/DSC fields, HDMI FRL and TMDS/TB encoder fields, DP 128b/132b symbol encoder/DPHY fields, DLPC trigger/counter fields, DPIA microcontroller/performance fields, and Azalia ACP endpoint fields.

## APIs And Data Defined

- The API surface is macro data for register bitfields. Each macro has the generated shape `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.
- These macros are meant to be paired with register offset macros from the matching DCN 3.5.1 offset header and then consumed by AMD display register access helpers and register-table macros.
- MPCC MCM definitions at lines 51076-51119 cover 1D LUT RAMB exponential region offsets/segment counts and MCM shaper/3DLUT/1DLUT memory power force, disable, low-power-mode, and state fields.
- OTG definitions at lines 51125-51330 repeat the same field shape for OTG0 through OTG3: vertical count stop, DLPC resync/snapshot state, long-vblank status, CRC window double-buffer enable, CRC0/CRC1 window readback rectangles, and DRR vcount tracking.
- DP/DIG definitions at lines 51335-51926 cover DP0-DP4 MSA transmission enable, MST secondary allocation table encryption fields and status mirrors, ALPM scrambled-zero controls, stream/link symbol counters, plus DIG front-end/back-end clock enable/reset/mode, FIFO level, HDMI control, and enable bits for DIG0-DIG4.
- AFMT definitions at lines 51931-51978 and 52435-52442 cover ACP packet type/type-dependent bytes and blank test data enable for AFMT0-AFMT5.
- DIO and GPIO definitions at lines 51981-52247 cover DPIA mux enable/reset/source selection, DDC I2C clock enables, DCN/DIO status, DIO clock-gate disable fields, PSP interrupt status/clear, stream mapper selection, UNIPHY channel crossbar selections, intercept/soft reset, DDCVGA mask, generic/HPD drive strength, transmit impedance, and PWRSEQ0/PWRSEQ1 GPIO control.
- DSCC/DSC definitions at lines 52250-52326 cover per-instance DSCC ICH/reset/interrupt fields and DSC top/debug clock-gating/test fields for instances 0-3.
- HDMI FRL and stream encoder definitions at lines 52329-52432 cover HDMI link encoder enable/reset/clock state, FRL lane count/training/scrambler/training-pattern fields, jitter/meter-buffer/memory-power fields, stream encoder clock/input mux, and clock-ramp FIFO controls/status.
- HDMI TB encoder definitions at lines 52451-52842 cover encoder reset, pixel format/deep color/DSC mode, packet and ACR controls, VBI/audio/infoframe/generic packet scheduling for generic packets 0-14, double-buffer state, ACR CTS/N values, buffer/memory controls, metadata packet controls, active/blank dimensions, CRC control/result, encryption, borrow mode, and input FIFO error.
- DP symbol encoder and DPHY definitions at lines 52845-53001 cover per-encoder FIFO maximum level, MSA transmission enable, BS/symbol counters, 128b/132b DPHY TPS2 period, encryption/SAT VC fields, cipher error, LLCP/cycle counters, and counter control for two DPHY instances.
- DLPC and DPIA definitions at lines 53003-53325 cover DLPC enable/trigger/status/counter fields, DPIA MU global/per-port clock control, per-port reset sequencing, TPI credit status, max credit count, interrupt status/control/ack, microsecond time base, hidden-port status, IO enable, six performance counters, counter index/data, and spare state.
- Azalia definitions at lines 53327-53428 cover F2 codec ACP index/data and F0 endpoint 0-5 ACP packet fields plus endpoint fine-grain clock-gating repeat disable for endpoints 0-4. Endpoint 5's clock-gating field is not visible before the chunk ends.

## Control Flow

There is no direct runtime control flow in this header slice. Runtime display code indirectly uses these constants when constructing read-modify-write operations for DCN 3.5.1 registers.

The typical consuming flow is:

1. DCN 3.5.1 display code includes this `*_sh_mask.h` file and the matching `*_offset.h` file.
2. Register list macros or table initializers paste symbolic register and field names into offset, shift, and mask macro names.
3. MMIO helpers read a register, clear `*_MASK`, shift a field value by `*__SHIFT`, and write the updated value back.
4. Hardware state changes in the display pipeline, output encoders, audio metadata path, DPIA fabric, or power/clock domains according to the programmed fields.

The visible macro groups imply several control paths in consumers: enabling/stopping OTG timing, collecting CRC windows, programming DP MST encryption/SAT state and symbol counters, gating DIG/DIO/DPIA clocks, routing stream/DPIA sources, configuring HDMI FRL/TB packet generation, acknowledging DPIA interrupts, and programming Azalia ACP packet metadata.

## State And Data Effects

- This chunk has no mutable software state. Its definitions are compile-time constants.
- Consumers can use these constants to mutate hardware MMIO state for display timing, output-link configuration, packet scheduling, clock gating, memory power state, interrupt acknowledgement, reset control, GPIO drive behavior, and performance counters.
- Several fields are status/readback fields rather than write controls, including OTG CRC readback windows, OTG/DLPC/DRR counters, DP/DIG/DIO/DPIA clock-on/status bits, DP encryption status/cipher error, HDMI FIFO/CRC/meter status, DSCC interrupt occurrence, and DPIA TPI/interrupt/local status.
- Many blocks are instance replicated. Correct state targeting depends on matching instance prefixes, such as `OTG0`-`OTG3`, `DP0`-`DP4`, `DIG0`-`DIG4`, `DSCC0`-`DSCC3`, `DSC_TOP0`-`DSC_TOP3`, `DP_SYM32_ENC0`-`DP_SYM32_ENC3`, and `DPIA_PORT0`-`DPIA_PORT3`.
- Some fields affect power and reset sequencing directly: MPCC MCM memory power, OPP/DIO/DIG/DSC/endpoint clock-gating repeat-disable fields, HDMI FRL/TB memory power, DCIO soft reset, per-port DPIA reset control, and DLPC trigger clear/status bits.

## Dependencies

- This file depends on consumers including it as part of the generated AMD ASIC register set. It is not useful alone without matching register offsets from `dcn_3_5_1_offset.h`.
- Register access depends on AMD display MMIO helpers and register-field macros that combine `mm<REGISTER>` offsets with `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` constants.
- Hardware semantics depend on DCN 3.5.1 display blocks: MPC/MPCC MCM, OPP, OTG/OPTC, DP/DIG/AFMT, DIO/DCIO/GPIO/PWRSEQ, DSC/DSCC, HDMI FRL/TB, DP 128b/132b DPHY/SYM32, DLPC, DPIA MU, and Azalia.
- Cross-file consumers are expected in AMD display DC resource, link encoder, stream encoder, timing generator, DSC, GPIO, audio, and DPIA support code. This chunk does not show those call sites.
- The exact numeric values should be treated as generated ASIC contract data, likely from AMD's internal register database, not hand-authored logic.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. Changing a shift or mask can silently write the wrong hardware bits even while the code still compiles.
- Shift/mask pairs must stay paired by exact generated macro name. Token-pasting consumers are sensitive to spelling, instance number, field suffix, and the double-underscore convention.
- The chunk starts inside `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, so a local shift/mask balance check will see four masks without their corresponding shifts.
- The chunk ends after `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` masks. The adjacent `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS` pair, if present, is outside this range.
- Repeated blocks have intentionally identical field layouts across instances. Bulk editing can accidentally copy one instance prefix or field set into another, producing valid C with wrong hardware targeting.
- Some fields are write-one-clear, trigger, reset, power, or interrupt acknowledgement controls. Consumers must not treat all fields as ordinary retained configuration bits.
- Several status fields share the same masks as control mirrors. Generated status/control naming must remain intact so consumers can distinguish readback from programming paths.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` must retain their unsigned-style literal form used throughout the generated header.

## Unresolved Cross-Chunk References

- The shifts for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29` fields are before line 51076.
- Register groups before this chunk define earlier MPCC MCM LUT regions and likely other DCN 3.5.1 bitfields that complete the surrounding generated header.
- Register groups after line 53428 likely continue Azalia endpoint 5 and later endpoint/audio/display definitions, plus the eventual include-guard close.
- The matching offset header is needed to resolve absolute MMIO register addresses; this chunk only supplies field positions.
- The driver code that sequences these fields is outside the chunk, so ordering requirements for resets, power transitions, packet programming, interrupt acknowledgement, and status polling cannot be proven from this slice alone.
- Hardware reset values, access types, and side effects are not encoded in these macros and must come from the register specification or consuming code.
