# Chunk Research: chunk_3a260f5a8112_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 15167-16653

## Scope

This chunk is the final portion of the DCE 10.0 register mask/shift header. It contains only preprocessor constants and the closing include guard for `DCE_10_0_SH_MASK_H`. The constants define bit masks and bit shifts for display interrupt continuation registers, DCO/DIG power-clock-reset/debug controls, DC and generic I2C/DDC engines, and XDMA master/slave registers.

The chunk starts in the middle of the `DISP_INTERRUPT_STATUS_CONTINUE5` register field list and ends with `#endif /* DCE_10_0_SH_MASK_H */`, so it is both a partial continuation of earlier interrupt definitions and the physical end of the header.

## APIs

The API surface is a large set of `#define` symbols following the AMD generated naming convention:

- `<REGISTER>__<FIELD>_MASK` gives the raw bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit position used to pack or extract the field.

Visible register families:

- `DISP_INTERRUPT_STATUS_CONTINUE5` through `DISP_INTERRUPT_STATUS_CONTINUE9` expose interrupt status bits for CRTC6 events, DIGF/DIGG DisplayPort events, HPD6/AUX6 events, DCRX/DCCG/DCI/DCO/DCFE/WB performance monitor counters, CWB interrupt events, AUX GTC sync lock/error events, and continuation bits chaining to the next status register.
- `DCO_MEM_PWR_STATUS`, `DCO_MEM_PWR_CTRL`, and `DCO_MEM_PWR_CTRL2` expose display controller memory power state/control fields for I2C, TVOUT, MVP, DisplayPort blocks `DPA` through `DPG`, and HDMI0 through HDMI6.
- `DCO_CLK_CNTL` and `DCO_CLK_RAMP_CNTL` expose clock gating and clock ramp disable bits for DCO, ABM, DVO, DAC, FMT0 through FMT5, and DIGA through DIGG.
- `DPDBG_CNTL` and `DPDBG_INTERRUPT` expose DisplayPort debug enable/input/symbol-clock/error-detection/line-length controls and FIFO-overflow interrupt mask/type/ack/occurred/status fields.
- `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DCO_STEREOSYNC_SEL`, `DCO_TEST_DEBUG_INDEX`, and `DCO_TEST_DEBUG_DATA` expose power-management reset/busy, per-block soft reset, stereo sync selection, and debug index/data fields.
- `DC_I2C_*` registers define the main display I2C/DDC controller interface: control, arbitration, interrupt control, software status, per-DDC hardware status, per-DDC speed/setup, transaction descriptors, data FIFO/indexing, VGA DDC, EDID detect control, and DDC read request interrupts.
- `GENERIC_I2C_*` registers define a parallel generic I2C controller with control, interrupt, status, speed/setup, transaction, data, pin selection, and pin debug fields.
- `XDMA_*` registers define cross-DMA client configuration, local tiling, interrupts, clock gating, memory power, BIF/status/debug, master transfer controls, slave transfer controls, urgency/stall tuning, NACK status, performance measurement, latency, read-return buffer status, channel control, and remote GPU address fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect: C code elsewhere includes this header, then uses the masks and shifts when reading, writing, polling, acknowledging, or clearing hardware registers.

The implied hardware control flow is visible in the field groupings:

- Interrupt status continuation registers form a chain via fields such as `DISP_INTERRUPT_STATUS_CONTINUE5__DISP_INTERRUPT_STATUS_CONTINUE6_MASK`, continuing through later registers. Interrupt handlers must follow those continuation bits to inspect additional status registers.
- I2C transfers are modeled by programming control/arbitration, one or more transaction descriptors, data/index registers, and then observing done/abort/timeout/NACK/status bits. Separate interrupt fields provide mask, acknowledge, and status/occurred semantics.
- DCO/DIG reset and clock fields imply ordered enable/disable/reset sequences outside this header. The header only supplies the field encodings.
- XDMA master/slave operation is controlled by setup registers for surface address/pitch/dimensions/tiling, enable/read-request/channel fields, urgent/stall settings, and status bits for active, flushing, flip pending, NACK, performance, and latency observation.

## State And Register Semantics

- All state is hardware register state represented as 32-bit bitfields. The header itself stores no C state.
- Interrupt-related registers use recurring `*_STAT`, `*_INT`, `*_ACK`, `*_MASK`, `*_OCCURRED`, and `*_STATUS` patterns. Drivers must preserve the distinction between raw occurrence/status bits, enable/mask bits, and write-to-ack/clear bits.
- DCO memory power fields distinguish status (`*_MEM_PWR_STATE`) from control (`*_LIGHT_SLEEP_FORCE`, `*_LIGHT_SLEEP_DIS`, `*_MEM_PWR_FORCE`, `*_MEM_PWR_DIS`) and global HDMI power mode selection.
- DCO/DIG reset fields are per functional block: DAC/audio/DB clock/FMT/MVP/ABM/DVO for DCO and FE/BE reset pairs for DIGA through DIGG plus `DPDBG_SOFT_RESET`.
- I2C/DDC state includes bus ownership arbitration between software and DMCU, transaction count, per-transaction read/write/start/stop/stop-on-NACK/count fields, per-channel EDID detect state, and per-DDC read request interrupt state.
- The generic I2C block mirrors the main I2C programming model but uses narrower transaction/data index fields and adds explicit SCL/SDA pin selection/debug fields.
- XDMA state spans memory identity/security (`SWAP`, `VMID`, `PRIV`), tiling layout, power and clock gating, BIF errors, debug ports, master/slave enable/reset/active bits, local and remote addresses, channel dimensions, cache and TLB power state, urgent thresholds/timers, NACK tags/clear bits, and performance/latency counters.

## Dependencies

- This header depends on the companion address/register definition headers that define the register offsets corresponding to these mask/shift names. This chunk only defines field layout, not register addresses.
- Consumers depend on common AMDGPU/DC register helpers that combine these macros with read-modify-write operations, field packing, and field extraction.
- Correct use depends on the DCE 10.0 hardware specification or generated register database that established the bit positions. The chunk gives raw encodings but not valid enumerated values for multi-bit fields such as power states, I2C status, clock selectors, tiling modes, VMIDs, NACK codes, or GSL groups.
- Interrupt handling depends on driver code outside this chunk that maps these status bits to Linux DRM/AMDGPU interrupt sources.
- I2C/DDC behavior depends on display connector/DDC/AUX code elsewhere in the AMD display stack, plus DMCU arbitration logic for shared hardware ownership.
- XDMA behavior depends on higher-level XDMA setup paths, memory controller/PCIe configuration, surface tiling interpretation, and any cross-GPU transfer management code.

## Risks

- Chunk-boundary risk: line 15167 starts after the beginning of `DISP_INTERRUPT_STATUS_CONTINUE5`, so the complete field list for that register is split across chunks.
- Generated-header risk: these constants are likely machine-generated from hardware register metadata. Manual edits are high risk because one wrong mask or shift silently corrupts register programming.
- Macro naming contains double `MASK` patterns for fields whose hardware name ends in `MASK`, for example `*_MASK_MASK`. Consumers must use the exact generated symbol rather than trying to derive names ad hoc.
- Multi-bit fields expose only masks and shifts, not valid value ranges or enum meanings. Callers can compile invalid field values unless higher-level helpers validate them.
- Interrupt fields with ack/clear semantics can be destructive if written incorrectly. Confusing `*_ACK`, `*_MASK`, `*_STAT`, or `*_OCCURRED` bits can either lose interrupts or leave them stuck pending.
- Several I2C and XDMA fields control resets, bus ownership, stalls, urgent thresholds, memory readiness, remote addresses, and NACK clearing. Misprogramming can hang a display bus, corrupt a transfer, or mask hardware faults.
- The file ends at this chunk, so any missing include guard or accidental trailing edit would affect all users of this generated header.

## Unresolved Cross-Chunk References

- The start of `DISP_INTERRUPT_STATUS_CONTINUE5` is in the previous chunk and is needed for a complete description of that register.
- Earlier chunks define the other DCE 10.0 mask/shift macros and the opening include guard.
- Register offset definitions for these masks are outside this file or in companion generated headers.
- The helper macros/functions that consume `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` are outside this chunk.
- The runtime interrupt, I2C/DDC, DCO/DIG reset/clock/power, and XDMA programming sequences are implemented in AMDGPU/DC source files outside this generated mask header.
- Enumerated meanings for multi-bit field values are not visible in this chunk and must be resolved from hardware docs, generated enum headers, or consuming driver code.
