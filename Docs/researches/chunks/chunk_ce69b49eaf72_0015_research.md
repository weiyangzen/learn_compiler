# Chunk Research: chunk_ce69b49eaf72_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 34837-37207

## Scope

This chunk is a generated-style AMD DCE 12.0 register field header slice. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory-mapped display controller registers. There are no C functions, types, initializers, or executable statements in the requested range.

The range starts inside the `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` register's mask definitions and ends at the first `DIG0_DIG_RANDOM_PATTERN_SEED` shift define. The surrounding register group continues before and after this chunk.

## APIs And Data Defined

The visible API surface is a set of `#define` names consumed by AMDGPU display code and register helper macros. Each register field normally has two constants:

- `<register>__<field>__SHIFT`, giving the right-shift amount for the field.
- `<register>__<field>_MASK`, giving the raw bit mask to isolate or update the field.

Major register groups covered here:

- `CRTCV1_*`: tail of vertical CRTC timing-related definitions, including external timing sync interrupt/signal interrupt masks, static screen control, 3D structure control, global swap lock (`GSL`) vsync gap/window/control fields.
- `HPD0_*` through `HPD5_*`: six repeated hot-plug detect blocks, each defining interrupt status/control, HPD enable/timers, DisplayPort fast-training delay/enables, and connect/disconnect toggle filter delays.
- `DC_PERFMON2_*`: display performance monitor block 2, including perf counter control/state, perfmon enable/mode controls, counter value interrupt misc fields, and low/high counter value registers.
- `DP_AUX0_*` through `DP_AUX5_*`: six repeated DisplayPort AUX channel blocks. Each channel defines AUX transaction control, software control/data/status, arbitration, interrupt control, LS status/data, DPHY TX/RX controls/status, and GTC sync error/status/controller fields.
- `DIG0_*`: beginning of digital front-end block 0, including source selection, stereo sync gating, output CRC, clock/test pattern fields, and the first random-pattern seed shift.

The chunk is part of the file guarded by `_dce_12_0_SH_MASK_HEADER`; the guard and license are outside the requested line range.

## Control Flow

There is no local control flow. These constants affect runtime behavior only when included by driver code that reads, writes, or updates hardware registers.

Expected consuming flow outside this chunk is:

- Select a register address from the companion `dce_12_0_d.h` style address header.
- Use a field's `SHIFT` and `MASK` constants to pack a value for a register write, unpack a value from a register read, or perform read-modify-write updates.
- For interrupt-style registers, drivers usually read status bits, write ACK/CLEAR bits, and enable or disable interrupt bits using these masks.
- For HPD and DP AUX blocks, code normally sequences detect, AUX transaction, reply/status polling, timeout/error handling, and interrupt acknowledgement through the fields defined here.

Because this file only exposes masks and shifts, policy decisions such as when to enable HPD, how to arbitrate AUX access, how to clear GTC sync errors, or how to configure DIG output tests are all outside the chunk.

## State And Data Effects

This chunk itself has no storage and mutates no state. Its constants describe stateful hardware registers:

- `CRTCV1_*` fields represent timing sync, static-screen, 3D structure, and GSL state/control bits for a CRTC instance.
- `HPD[0-5]_*` fields expose hot-plug sense/status bits, interrupt acknowledgement/enables, debounce/filter timers, HPD enable, and fast-training triggers.
- `DC_PERFMON2_*` fields expose performance counter selection, clear/send/update control bits, counter state, interrupt threshold/enable/ack bits, and counter values.
- `DP_AUX[0-5]_*` fields expose AUX request command/address/bytes, reply/status/error flags, FIFO/indexed software data windows, arbitration owner/state, DPHY timing controls, TX/RX state, and GTC sync status/error acknowledgement bits.
- `DIG0_*` fields expose digital front-end source/start control, output CRC controls/result, clock pattern, test pattern, and part of random pattern seed configuration.

Incorrect constants in this header would not fail locally, but would cause incorrect register programming in any driver path that relies on the affected field.

## Dependencies

- This header depends only on the C preprocessor; no included declarations are needed for the constants themselves.
- It is paired with register address definitions elsewhere in the same AMD ASIC register include tree, commonly `dce_12_0_d.h` or related generated address headers.
- Consumers are expected to use these names with AMDGPU/DC register access macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing helpers, or equivalent read/write helpers in the DRM AMD display stack.
- Semantic correctness depends on the DCE 12.0 hardware register specification: the header encodes bit positions and masks but does not document legal values, side effects, reset values, or write-one-to-clear behavior.

## Risks And Invariants

- The line range is not syntactically or semantically self-contained. It begins with the final three masks for `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`, whose shift definitions are immediately before the chunk, and ends after only one shift for `DIG0_DIG_RANDOM_PATTERN_SEED`, whose remaining shift and masks are after the chunk.
- The repeated HPD and DP AUX channels must remain structurally identical except for their numeric instance prefixes. A copy/paste or generation error in one channel could affect only that connector/AUX instance and be difficult to diagnose.
- `SHIFT` and `MASK` pairs must agree. If a field mask does not cover the bits implied by its shift and width, register helper macros can silently clobber adjacent fields or extract bad values.
- Interrupt/status fields include ACK, CLEAR, ENABLE, TYPE, and STATUS style names. Driver code must know which bits are read-only, write-one-to-clear, or latched; the mask header alone does not encode those access rules.
- DP AUX request/status fields are dense and error-prone: command, address byte, byte count, reply byte count, timeout, partial-byte, invalid-start/stop, defer, NACK, HPD disconnect, and overflow fields share the same control/status words. Bad masks can break monitor detection, EDID reads, link training, or GTC sync.
- All constants use long integer suffixes such as `0x...L`. Porting or regeneration should preserve widths sufficient for high-bit masks like `0x80000000L` and `0xF0000000L`.
- Since this appears generated from hardware register metadata, manual edits carry high risk unless validated against the upstream generated source or register database.

## Unresolved Cross-Chunk References

- The complete `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` field set starts before line 34837.
- The complete `DIG0_DIG_RANDOM_PATTERN_SEED` field set and subsequent `DIG0` registers continue after line 37207.
- Register address constants for these masks are outside this chunk, so this range alone cannot map fields to MMIO offsets.
- Driver code that consumes these constants is outside the chunk; usage sites are needed to determine which fields are active on DCE 12.0 hardware and which are legacy or diagnostic-only.
- Hardware semantics for valid enum values, reset values, read/write permissions, and write-one-to-clear behavior are not visible in this generated mask header.
