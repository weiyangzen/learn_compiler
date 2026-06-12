# Chunk Research: chunk_e2c5ad5c8546_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 11040-13259

## Scope

This chunk is a generated AMD DCN 3.5 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, types, variables, or executable statements. The visible API is a large set of `#define` names whose structure encodes hardware block, register, field, and whether the constant is a field `__SHIFT` or `_MASK`.

The range starts inside the `DC_PERFMON4_PERFCOUNTER_CNTL` field list, so the first visible entries are masks whose corresponding shifts are in the previous chunk. It ends inside `HUBP1_DCSURF_TILING_CONFIG`, after the first `SW_MODE` mask and before the remaining masks for fields whose shifts are visible here.

## APIs And Data Defined

- Defines 2,220 macros in this line range: 1,108 `__SHIFT` macros and 1,112 `_MASK` macros. The mismatch is boundary-driven: the chunk starts with tail masks for `DC_PERFMON4_PERFCOUNTER_CNTL` and ends before all masks for `HUBP1_DCSURF_TILING_CONFIG`.
- Completes most of `DC_PERFMON4` after the first-register tail, including counter control 2, per-counter state selectors for counters 0-7, perfmon run/control, count-off interrupt fields, current-value interrupt status/ack fields, and high/low read fields.
- Defines a broad Azalia/HD-audio display-audio section: codec endpoint index/data pairs 0-7, controller clock gating, DTO phase/module and forced DTO selection, audio SOCCLK behavior, underflow filler sample, data/BDL/CORB/RIRB/DP DMA controls, global capabilities, stream arbitration, CRC engines, memory power control/status, root/function parameter fields, codec power/reset/subsystem/synchronization controls, GTC group offsets, audio port connectivity override fields, stream index/data pairs 8-15, and input endpoint index/data pairs 0-7.
- Defines `DCHUBBUB` and related hub/bubbub fields for SDPIF configuration and errors, physical VM request behavior, force-IO status, framebuffer/AGP/local-HBM address windows, memory power controls for SDPIF, return path, compbuf, DET, and hubbub memory, CRC capture, DCC statistics, compbuf and DET allocation, debug controls, arbitration outstanding limits, saturation/QoS force, DRAM state, watermark sets A-D, host VM, watermark-change handling, timeout controls, global timer, surface-check address/status registers, VTG0-VTG3 controls, soft reset, clock gating, DCFCLK timing, latency/performance measurement, vline snapshot, control/status, timeout interrupt, FMON, and test debug index/data.
- Defines full `DC_PERFMON5` and full `DC_PERFMON6` perfmon field families with the same layout as `DC_PERFMON4`: counter event/value/inc/run/interrupt selectors, counter-state muxing for eight counters, perfmon state/report/count-off interrupt control, current-value interrupt status/ack, current-value low/high, and perfmon low/high read fields.
- Defines `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` fields for page table depth/block size, page table base address high/low, start logical page high/low, and end logical page high/low.
- Defines global DCN VM default address and fault-control/status fields, including VM-range protection, fault disable/clear, fault VMID, protection fault, multiple-write fault, and fault address high/low.
- Defines the start of hub pipe instance 0: `HUBP0` surface format, rotation, mirroring, alpha plane, address/tiling config, primary/secondary viewport starts and dimensions for luma/chroma, request-size config for luma/chroma, hubp blank/reset/VTG/TTU/timeout/underflow control, hubp clock control, VMPG config, and DCFCLK/DPPCLK measurement windows.
- Defines `HUBPREQ0` request-side fields for surface pitch, VMID, primary/secondary luma/chroma surface addresses, metadata addresses, TMZ/DCC surface control, flip control and flip interrupt state, in-use and earliest-in-use addresses with VMID, expansion mode, TTU/QoS watermarks, DMDATA VM control, VM aperture, L1 TLB control, blanking/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor settings, reference-frequency conversion, DRQ limits, and request memory power control/status.
- Defines `HUBPRET0` return-side fields for DET enable/mode, memory power control/status, read-line control/value/status, and return-side interrupt mask/type/clear/status.
- Defines `CURSOR0_0` fields for cursor enable/mode/2x magnification/pitch/line-per-chunk, cursor address high/low, size, position, hot spot, stereo behavior, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- Starts hub pipe instance 1 with `HUBP1_DCSURF_SURFACE_CONFIG`, `HUBP1_DCSURF_ADDR_CONFIG`, and the beginning of `HUBP1_DCSURF_TILING_CONFIG`.

## Control Flow

There is no local control flow. The file contributes constants that the C preprocessor expands at driver build time.

The implicit runtime flow is in external AMDGPU DC code:

- ASIC-specific register tables select DCN 3.5 offsets and field masks/shifts.
- Register helper macros combine a register offset with these field constants to pack write values or extract read values.
- Display-audio code programs Azalia endpoint, stream, codec-function, DMA, CRC, and power fields.
- Hub/bubbub code programs VM apertures, memory power, DCHUBBUB arbitration and watermarks, timing, clock/reset, timeout, debug, and performance-measurement fields.
- HUBP/HUBPREQ/HUBPRET/cursor code programs surface format, tiling, addresses, flips, QoS/TTU, VM/TLB, cursor fetch, DMDATA, interrupts, and memory power for hub pipe instance 0 and the start of instance 1.
- Perfmon code configures counter selection, start/stop triggers, counted value type, interrupt acknowledgement, and high/low value reads for DC perfmon instances 4-6.

## State And Data Effects

- This chunk declares no storage and directly mutates no software state.
- The constants indirectly define MMIO bit layout. Any consumer using these macros writes or reads hardware register state in DCN display, display audio, hub/bubbub, VM, HUBP, cursor, DMDATA, and performance-monitor blocks.
- Several fields are status/clear or status/ack pairs: Azalia CRC completion, DCHUBBUB SDPIF errors, force-IO sticky status, ROB overflow, timeout interrupt clear, DCC stat clear, HUBP timeout/underflow clear, HUBPREQ flip clear, DMDATA fault/underflow clear, HUBPRET interrupt clear, cursor DMDATA underflow clear, and perfmon counter interrupt ack.
- Address-bearing fields are split across low/high registers and sometimes duplicated for luma/chroma, primary/secondary, metadata, in-use, earliest-in-use, page table base, page range, and fault/default addresses. Correct pairing of high/low and plane-specific fields is required by callers.
- Repeated instance suffixes are semantically important. `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`, `DC_PERFMON4` through `DC_PERFMON6`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `AZF0STREAM*`, `VTG*`, and `HUBP/HUBPREQ/HUBPRET/CURSOR0_0` macros select distinct hardware instances or windows even when their field layout is parallel.

## Dependencies

- Depends on companion DCN 3.5 register offset headers for the corresponding address macros. This file defines bit positions and masks, not MMIO addresses.
- Depends on AMDGPU DC register accessor infrastructure that expects generated names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Depends on the hardware register database used to generate this header. Legal enumerations, reset values, side effects, and access permissions are not encoded here.
- Depends on cross-file display code for semantic mapping from driver concepts to field values, such as pixel formats, tiling modes, page-table depth, VM system access mode, QoS levels, DCC block sizes, flip modes, interrupt types, power modes, and perfmon event selectors.
- The visible generated layout appears intentionally parallel with other DCN generated headers, so downstream code likely relies on field-name stability across ASIC versions.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A wrong mask or shift can compile cleanly while programming the wrong hardware bits at runtime.
- Every complete field normally needs both a shift and mask definition. This chunk intentionally violates that locally only because of chunk boundaries; validation must check the full source file.
- Fields with `_CLEAR`, `_ACK`, `_STATUS`, `_INT`, `_ENABLE`, `_FORCE`, `_DIS`, `_GATE_DIS`, `_SOFT_RESET`, and memory-power names have behavioral side effects. Treating them as ordinary cached state can clear events, leave interrupts asserted, or disrupt clocks/power.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and high-nibble VMID/read-selector fields require unsigned-width-safe packing and extraction in consumers.
- Surface, metadata, VM, and fault address fields are split and replicated across luma/chroma and primary/secondary variants. Mixing these fields can lead to wrong memory fetches, VM faults, or corrupt display output.
- The repeated `DCN_VM_CONTEXT*` blocks must remain structurally consistent unless the ASIC register database intentionally diverges a context. The visible range shows identical field layout for contexts 0-15.
- `HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, and the start of `HUBP1` are instance-specific. Code generation or manual mapping must not collapse instance 0 and instance 1 names.
- The line range cuts through logical blocks at both ends, so local analysis cannot prove completeness of `DC_PERFMON4_PERFCOUNTER_CNTL` or `HUBP1_DCSURF_TILING_CONFIG`.

## Unresolved Cross-Chunk References

- Lines before 11040 contain the initial `DC_PERFMON4_PERFCOUNTER_CNTL` shift macros and early masks for event/value/inc/hardware-control fields that pair with the first masks visible here.
- Lines after 13259 contain the remaining `HUBP1_DCSURF_TILING_CONFIG` masks and likely the rest of hub pipe instance 1 plus following repeated display-pipe blocks.
- Companion offset definitions for all registers named in this chunk are outside this chunk.
- Call sites that program Azalia, DCHUBBUB, DCN VM, HUBP/HUBPREQ/HUBPRET, cursor/DMDATA, and DC perfmon registers are outside this header, so exact sequencing, locking, polling, and interrupt handling are unresolved here.
- Legal values for encoded fields such as pixel format, rotation, tiling `SW_MODE`, page-table depth/block size, VM system access mode, DCC indication block, flip mode, stereo sync mode, QoS/TTU controls, memory-power mode, endpoint/stream indexes, and perfmon events are not defined in this chunk.
