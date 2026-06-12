# Chunk Research: chunk_141414f4d74f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 4815-7456

## Scope

This chunk is a generated-style slice of the DCN 3.6 shift/mask header. It defines register field bit positions and bit masks for AMD display hardware blocks. There are no functions, structs, enums, storage objects, preprocessor conditionals, or executable statements in this range.

The range contains 2,087 `#define` lines. Each normal field appears as a `REGISTER__FIELD__SHIFT` macro and/or a matching `REGISTER__FIELD_MASK` macro. The chunk begins in the tail of DMCUB register fields, covers complete DWB/writeback, MCIF writeback, MMHUBBUB, Azalia audio, and most of a DCHUBBUB arbitration block, then stops partway through `DCHUBBUB_SDPIF_CFG0`.

## APIs And Data Defined

The exported API is preprocessor metadata consumed by DC register access helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `FD_SHIFT`, and `FD_MASK`. The visible naming convention is:

- `REGISTER__FIELD__SHIFT`: bit offset used to pack or extract `FIELD`.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

Major register families in this range:

- DMCUB tail fields: GPINT data input/output registers, undefined-address fault address, light-sleep wake interrupt enable, memory power control, timer current, processor ID, soft reset, region 3 AXI space, and scratch registers 19-23.
- DWB top block, `dce_dc_wb0_dispdec_dwb_top_dispdec`: display writeback enable/clock gating, memory power, frame capture mode/rate/crop/source/window sizing, DWB update lock/pending, CRC control and RGBA CRC masks/results, output format/range, MMHUBBUB backpressure counters, host read rate, overflow status/counter, and soft reset.
- DWB color-processing block, `dce_dc_wb0_dispdec_dwbcp_dispdec`: HDR multiplier, gamut remap mode/format and A/B 3x4 coefficient banks, output gamma control, LUT index/data/control, and two complete OGAM RAM banks (`RAMA` and `RAMB`) with start/end control, base/slope, offsets, and region controls 0-33.
- DC performance monitor instances: `DC_PERFMON3`, `DC_PERFMON4`, and `DC_PERFMON5` counter control, state, monitor control, current-value interrupt/misc, high/low result registers.
- MCIF writeback block, `dce_dc_mmhubbub_mcif_wb0_dispdec`: buffer-manager control/status, pitch, four buffer status/status2 groups, arbitration, SCLK/self-refresh/clock-gater controls, buffer Y/C addresses and high-address parts, buffer luma/chroma sizes, per-buffer resolutions, VMID/security, QoS, p-state duration, and minimum time-to-overflow.
- MMHUBBUB block, `dce_dc_mmhubbub_mmhubbub_dispdec`: writeback p-state and client watermarks, warmup configuration/control/base/region/VMID, WBIF/phase counters, memory power status/control, clock control, soft reset, DMU error status, and client unit ID.
- Azalia/HDA controller and codec blocks: controller clocking, DTO, DMA controls, payload capacities, stream arbiter, CRC controls/results, memory power control/status, root codec parameters and controls, port connectivity, GTC offsets, global audio clock/memory power request, stream index/data registers 0-15, output endpoint index/data registers 0-7, and input endpoint index/data registers 0-7.
- DCHUBBUB global block, `dce_dc_dchubbubl_hubbub_dispdec`: DF outstanding request limits, saturation/QoS force, DRAM-state control, USR retraining control, watermark sets A-D for urgency, retraining, refcyc trip-to-memory, SR enter/exit including Z8, UCLK/FCLK p-state changes, fractional urgent bandwidth nominal/flip, HostVM controls, watermark change control, MALL state, timeout/global timer, surface-check addresses 0-3, VTG controls 0-3, soft reset, DCHUBBUB/DCFCLK clock controls, performance counters, vline snapshot, timeout interrupt/status, and `FMON_CTRL`.
- Start of DCHUBBUB SDPIF block: only the first seven `DCHUBBUB_SDPIF_CFG0` shift definitions are inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The file order follows the generated hardware register database:

1. Finish DMCUB field definitions started in an earlier chunk.
2. Define DWB front-end, DWB color-processing, and writeback perfmon fields.
3. Define MCIF writeback and MMHUBBUB writeback memory-interface fields.
4. Define Azalia controller/root/misc/perfmon/stream/endpoint fields.
5. Define DCHUBBUB arbitration, timing, timeout, and monitor fields.
6. Start the DCHUBBUB SDPIF configuration block.

Runtime sequencing is implemented by consumers that include this header, build register descriptors, and use the shift/mask values to program hardware.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, take locks, or change driver state.

The macros indirectly affect hardware state through consumers:

- `dmub/src/dmub_dcn36.c` includes `dcn_3_6_0_sh_mask.h` and uses `FD_MASK`/`FD_SHIFT` to initialize the DCN 3.6 DMUB register field tables, including DMCUB fields visible at the start of this chunk.
- `dc/resource/dcn36/dcn36_resource.c` initializes DCN 3.6 resource shift/mask tables from inherited DCN 3.5 lists; DCHUBBUB fields visible here are part of the hubbub table surface used by hubbub programming code.
- DWB and MCIF writeback fields feed the display writeback path: frame capture setup, output formatting, gamma/remap programming, buffer address/pitch/size setup, watermark programming, interrupt/status handling, and overflow recovery.
- Azalia fields are used by audio code to expose HDA/codec parameters, stream and endpoint access, CRC testing, DMA controls, DTO setup, and memory-power behavior.
- DCHUBBUB fields govern shared display memory arbitration, p-state/self-refresh/MALL policy, HostVM behavior, timeouts, performance measurement, and surface-in-use checks.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` supplies the paired register offsets and base indices. This chunk only supplies field positions and masks.
- `dmub/src/dmub_dcn36.c` includes both the DCN 3.6 offset and shift/mask headers, then initializes DMUB-facing register offset, mask, and shift tables through `DMUB_DCN35_REGS()`, `DMCUB_INTERNAL_REGS()`, and `DMUB_DCN35_FIELDS()`.
- `dc/resource/dcn36/dcn36_resource.c` includes this generated header and populates DCN 3.6 resource masks/shifts with macros inherited from DCN 3.5 components, including `HUBBUB_MASK_SH_LIST_DCN35`.
- DWB/MCIF consumers are in the DC writeback stack, especially `dc/mmhubbub/dcn32/dcn32_mmhubbub.[ch]` for MCIF writeback register lists and field lists, plus `dc/core/dc_stream.c` and writeback-facing DM code for stream writeback lifecycle.
- Azalia consumers are in `dc/dce/dce_audio.[ch]`, which uses endpoint index/data and codec function parameter fields through the common register helper layer.
- DCHUBBUB consumers are in hubbub implementations such as `dc/hubbub/dcn32`, `dc/hubbub/dcn35`, and inherited DCN 3.6 resource tables. These code paths program watermarks, request limits, clocks, timeouts, SDPIF, and state-readback fields.
- The low-level AMD display register helper macros depend on exact spelling of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; generated `SF`/`HUBBUB_SF`/similar macros concatenate names against this header.

## Risks And Invariants

- Boundary risk: the chunk starts after `DMCUB_CNTL` and `DMCUB_GPINT_DATAIN0`; DMCUB definitions here are not a complete DMCUB block.
- Boundary risk: line 7456 stops partway through `DCHUBBUB_SDPIF_CFG0`. The remaining shift fields and all masks for this register are after the chunk, so this slice alone cannot fully initialize or validate that register's field metadata.
- Shift/mask pairs must remain synchronized. A correct shift with a stale mask, or vice versa, can silently corrupt adjacent hardware fields during `REG_UPDATE`-style read-modify-write operations.
- The DWB OGAM RAMA/RAMB region controls are highly repetitive. Generation or merge mistakes are hard to spot because names differ only by bank, color, or region number.
- MCIF writeback buffer registers repeat across four buffers. Misindexed buffer status/address/size fields could write captured frames to the wrong buffer, fail to fence addresses, or hide overrun/new-content status.
- DCHUBBUB watermark fields are power/performance critical. Incorrect masks for urgency, self-refresh, Z8, UCLK/FCLK p-state, or fractional bandwidth fields can cause underflow, excessive latency, or blocked low-power transitions.
- HostVM, VMID, security/TMZ, MALL, and surface-check fields affect memory translation and protection behavior. Bad field definitions can turn into data corruption or isolation bugs rather than simple display failures.
- Azalia DMA, stream, endpoint, and memory-power fields are shared with audio functionality. Incorrect masks can break HDMI/DP audio, stream enumeration, CRC diagnostics, or power transitions.
- `*_CURRENT`, status, interrupt-clear, ACK, and power-state fields may have read-only or write-one-to-clear semantics in hardware. This header encodes positions, not access policy; consumers must know which fields are safe to write.
- Macro namespace is global. Including incompatible ASIC-family `*_sh_mask.h` headers in one translation unit can collide on register names and route consumers to the wrong field layout.

## Unresolved Cross-Chunk References

- Earlier chunks contain the file header, include guard, many preceding DCN 3.6 blocks, and the start of DMCUB definitions including `DMCUB_CNTL`, `DMCUB_GPINT_DATAIN0`, and scratch registers before 19.
- Later chunks contain the rest of `DCHUBBUB_SDPIF_CFG0`, `DCHUBBUB_SDPIF_CFG1/CFG2`, later DCHUBBUB/VM/debug/register blocks, and the file-level closing guard.
- The paired offset/base-index macros in `dcn_3_6_0_offset.h` are outside this chunk and are required to turn these fields into actual MMIO accesses.
- The enum values and semantic meanings for many multi-bit fields, such as DWB output format, frame capture rate, Azalia stream formats, HostVM modes, MALL states, and FMON modes, are not defined in this chunk.
- The register programming order, lock/update protocol, interrupt handling, polling delays, and hardware access restrictions live in consumer driver code and hardware documentation, not in this macro-only slice.
