## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for hardware register fields, used by driver code to compose, extract, and update memory-mapped GPU display/audio registers without hard-coding bit positions.

Purpose:
- Provides bit layout constants for display controller blocks in DCN 3.1.5.
- Visible coverage includes VGA, MCIF writeback, MMHUBBUB, Azalia/HD-audio, DCHUBBUB arbitration, SDPIF/VM, return path DCC/CRC, and VM context registers.
- This chunk starts mid-file inside `DC_PERFMON3_*` definitions and ends truncated at `DCN_VM_CONTEXT8_PAGE_TA`, so it is only a partial view.

Important symbol groups:
- `DC_PERFMON3_*`, `DC_PERFMON4_*`, `DC_PERFMON5_*`: performance counter/event selection, counter state, run-enable, interrupt status/ack, high/low counter value fields.
- `VGA_*`, `D1VGA_CONTROL` through `D6VGA_CONTROL`: legacy VGA memory paging, rendering, sequencer reset, display pipe selection, status/interrupt clear, cache, QoS, and per-display VGA control.
- `MCIF_*`, `MCIF_WB_*`, `WBIF0_*`: memory client interface and writeback buffer manager fields, including buffer addresses, status, pitch, resolution, luma/chroma sizes, interrupt/lock bits, watermarks, VMID, clock/power controls.
- `MMHUBBUB_*`: warmup address/configuration, memory power state/control, soft reset, clock gating, client unit IDs, and writeback watermark coordination.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`: HD-audio controller, codec/root parameters, DMA behavior, DTO, CRC, stream indirect register index/data pairs, endpoint register index/data pairs, and audio memory power state.
- `DCHUBBUB_ARB_*`: hubbub arbitration, QoS forcing, DRAM state handling, watermark sets `A` through `D`, host VM controls, timeout/global timer controls.
- `DCHUBBUB_SDPIF_*`, `DCN_VM_*`: SDPIF status/configuration, VM framebuffer/AGP/local-HBM ranges, pipe security levels, and VM context page table controls/base/start/end addresses.
- `DCHUBBUB_RET_PATH_*`, `DCHUBBUB_CRC_*`, `DCHUBBUB_DCC_STAT*`, `DCHUBBUB_COMPBUF_*`, `DCHUBBUB_DET*`: return-path DCC constants, CRC configuration/results, DCC statistics, compression buffer sizing, DET sizing, and memory power controls.

Dependencies and integration role:
- This header has no functions or data structures in the visible chunk; it is consumed by C driver code through preprocessor macros.
- It likely pairs with register offset headers and AMD DC register access helpers that use `FIELD`, `REG_SET`, `REG_UPDATE`, or equivalent patterns.
- The macros encode hardware ABI: any incorrect mask or shift directly affects MMIO programming and can break display, audio, writeback, VM translation, power management, or diagnostics.

Risks:
- The constants must exactly match the ASIC register specification; manual edits are high risk.
- Many fields are repeated per instance, such as performance monitors, VGA display pipes, Azalia streams/endpoints, writeback buffers, and VM contexts; copy/paste or generation errors could affect only one instance and be hard to spot.
- Several status/ack/clear fields share nearby bits; using a mask as a value without shifting, or acknowledging the wrong bit, could lose interrupts or leave stale status.
- Address fields split low/high words and have constrained masks, for example `*_ADDR_Y_HIGH` and VM page table HI/LO fields; callers must preserve alignment and width expectations.
- Power, clock-gating, soft-reset, and watermark fields are timing-sensitive and can cause hangs, underflow, or corruption if programmed out of sequence.

Study notes:
- Treat comments like `// addressBlock: ...` as the main map of hardware blocks.
- Read symbols by pattern: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the raw bit mask.
- Single-register full-width fields use `0xFFFFFFFFL`; partial fields often expose packed multi-bit values that require shift/mask helpers.
- Repeated register families are useful for understanding hardware scaling: `MCIF_WB_BUF_1..4`, `AZF0STREAM0..15`, endpoint/input endpoint `0..7`, VM contexts `0..8` visible.
- Since this is a partial chunk, do not assume header guards, includes, register offsets, or later VM context definitions from this view alone.
