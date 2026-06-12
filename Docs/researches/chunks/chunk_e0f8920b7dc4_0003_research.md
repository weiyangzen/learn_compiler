# Chunk Research: chunk_e0f8920b7dc4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 4773-7226

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor definitions for bit positions and bit masks across display interrupt status/route registers, DMCUB/DMU control registers, MMHUBBUB and MCIF writeback registers, Azalia stream register accessors, and display performance-monitor blocks.

The range contains 2,158 `#define` entries and no C functions, structs, enums, inline code, or conditional compilation. The visible API is entirely textual: macros with names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Exports

The chunk exports register-field constants for these major families:

- Display interrupt status continuation registers: `DISP_INTERRUPT_STATUS_CONTINUE23`, `DISP_INTERRUPT_STATUS_CONTINUE24`, and `DISP_INTERRUPT_STATUS_CONTINUE25`. These cover DCPG domain power events, DSC underflow/core/perfmon events, DMCUB mailbox/timer/general events, HPO perfmon events, MMHUBBUB warmup, and ABM ready/update interrupts.
- Interrupt destination routing registers: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST`.
- DMU/RBBMIF/DMCUB registers under address blocks `dce_dc_dmu_fgsec_dispdec`, `dce_dc_dmu_rbbmif_dispdec`, and `dce_dc_dmu_dmcub_dispdec`. These include timeout/status/disable/flag fields, DMCUB region offsets and top addresses, code-window base/top/offset fields, interrupt enable/ack/status/type fields, external interrupt metadata, fault address registers, security/memory control, inbox/outbox mailbox pointers, timer registers, scratch registers, GPINT data registers, memory power control, and processor id.
- MMHUBBUB writeback and VGA registers under `dce_dc_mmhubbub_mcif_wb0_dispdec`, `dce_dc_mmhubbub_mmhubbub_dispdec`, and `dce_dc_mmhubbub_vgaif_dispdec`. These cover MCIF writeback buffer manager control/status, four buffer status/address/resolution groups, luma/chroma sizing, arbitration/QoS, clock gating, self-refresh, p-state/watermark handling, warmup control/addressing, memory power, soft reset, client unit ids, VGA split/control, and MCIF outstanding counters.
- Performance-monitor registers: `DC_PERFMON3_*` for the MMHUBBUB perfmon block and the start of `DC_PERFMON4_*` for the HDA/Azalia perfmon block. The fields expose event selection, counted-value selection, counter state, perfmon run/control status, interrupt status/ack bits, high/low counter values, and read selectors.
- HDA Azalia stream indexed accessors: `AZF0STREAM0_AZALIA_STREAM_INDEX`/`DATA` through `AZF0STREAM7_AZALIA_STREAM_INDEX`/`DATA`, plus `AZ_CLOCK_CNTL`.

## Control Flow

There is no runtime control flow in this slice. Including the header only expands C preprocessor symbols used by AMD display driver code when composing register writes, extracting register fields, routing interrupts, and decoding hardware status.

The generated ordering is still meaningful as hardware-map structure. It begins with the tail of a GPU timer bitfield family from the previous chunk, continues through a large interrupt status/destination section, then moves through explicit `addressBlock` comments for DMU, MMHUBBUB, HDA stream, and perfmon register blocks.

## State Model

The chunk models hardware register state as fixed bit layouts:

- Each field generally has a paired `__SHIFT` and `_MASK` macro. Single-bit fields use one-bit masks; packed multi-bit fields use contiguous masks such as 3-bit destination positions, byte-sized ids/counts, 13-bit width/height fields, 20-bit/21-bit timing fields, or full `0xFFFFFFFFL` data/address fields.
- Interrupt status and destination families encode display event state and routing policy. Bit 31 in `DISP_INTERRUPT_STATUS_CONTINUE23` and `CONTINUE24` points to the next continuation register, so consumers can traverse a chained interrupt status map.
- DMCUB state includes mailbox ring locations (`INBOX*`/`OUTBOX*` base, size, read pointer, write pointer), timer triggers/current values, GPINT data registers, scratch registers `0..15`, security reset/fault clear bits, and memory power/clock/reset controls.
- MCIF writeback state is arranged around four buffers. The repeated buffer groups expose active/locked/overflow/disable/mode/tag/current-line state, high/low Y and C addresses, luma/chroma sizes, and width/height resolution fields.
- MMHUBBUB state covers warmup, watermarks, memory power status/control, clock gating, soft reset, outstanding counters, VMID controls, and writeback/VGA client identifiers.
- Perfmon state is multi-counter. The `DC_PERFMON3` and `DC_PERFMON4` families include event selection, counter control, counter state selectors, run enable start/stop selectors, interrupt status/ack bits for counters 0 through 7, and split high/low value reads.

## Dependencies

This chunk depends only on the C preprocessor and on the surrounding generated AMD ASIC register headers. There are no includes or local type dependencies in this line range.

External driver consumers are expected to combine these field macros with companion register address macros from related DCN headers, commonly via AMD display register helper macros that take `REG`, `FIELD`, `MASK`, and `SHIFT` names. The naming contract is therefore the dependency surface: renaming or changing one macro can break compile-time references or silently corrupt register programming if a stale value still compiles.

The comments identify several hardware address blocks whose register addresses are not defined in this chunk. This file supplies bit layouts; consumers need address definitions elsewhere in the same ASIC register set to perform actual MMIO reads and writes.

## Risks

- The file is generated and highly repetitive. Manual edits to one instance, such as `OTG0_INTERRUPT_DEST` but not `OTG1_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, can create instance-specific behavior that is hard to notice in review.
- Register mask correctness is hardware-critical. A wrong shift or mask can acknowledge the wrong interrupt, route an interrupt to the wrong destination, clear a fault bit unintentionally, or program an invalid memory/QoS/power state.
- Several fields are status/ack/control pairs in adjacent bits or adjacent registers. Confusing status masks with ack masks in consumer code can leave interrupts uncleared or clear pending events unexpectedly.
- DMCUB mailbox and scratch registers use full-width masks. Consumers must apply the correct register semantics outside this header; the mask alone does not distinguish base addresses, sizes, pointers, commands, or arbitrary scratch data.
- MCIF writeback buffer groups are repeated for four buffers and include address, lock, overflow, new-content, and TMZ-related fields. Instance or buffer-number mixups can affect capture/writeback memory selection and security behavior.
- The chunk ends inside the `DC_PERFMON4_PERFCOUNTER_STATE` macro family, so any automated analysis that treats this report as a complete perfmon4 description would miss the trailing state fields and later `DC_PERFMON4_PERFMON_*` registers.

## Unresolved Cross-Chunk References

- Lines 4773-4776 are the tail of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`; the corresponding register comment and earlier D1-D4 shift/mask definitions are in the previous chunk.
- This chunk starts at `DISP_INTERRUPT_STATUS_CONTINUE23`, so earlier display interrupt continuation registers and any root interrupt-status entry points are outside the range.
- Interrupt destination macros here require companion register-address macros from other generated headers or other chunks; this slice only supplies shift/mask definitions.
- The DMCUB region list omits region 3 in the simple `REGION*_OFFSET` sequence and instead defines `REGION3_CW0..CW7` code-window base/top/offset groups. The meaning and use of that address-window split must be resolved from DMCUB programming code or adjacent register-address headers.
- `DC_PERFMON3` is complete in this chunk, but `DC_PERFMON4` begins at line 7160 and line 7226 cuts off during `DC_PERFMON4_PERFCOUNTER_STATE`. The next chunk must complete `DC_PERFMON4_PERFCOUNTER_STATE` and the remaining `DC_PERFMON4_PERFMON_*` definitions.
