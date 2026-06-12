# Chunk Research: chunk_8f1e9f7c2b7c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 9869-12383

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It has no executable C functions; its API is the preprocessor metadata used by register-helper code:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts at the tail of the `DC_PERFMON6` block, then covers the DCN hub pipe register field contracts for pipe instances 1 and 2, and starts pipe instance 3. The visible address blocks are `dce_dc_dcbubp1_*`, `dce_dc_dcbubp2_*`, and the beginning of `dce_dc_dcbubp3_*`.

## APIs And Data Contracts

- `DC_PERFMON6`, `DC_PERFMON7`, and `DC_PERFMON8` macros expose performance monitor/counter controls. `DC_PERFMON6` is partial at the beginning of this chunk; `DC_PERFMON7` and `DC_PERFMON8` include counter event selection, counted value type, counter state for slots 0-7, perfmon run/clock/interrupt control, interrupt status/ack fields, and high/low counter value fields.
- `HUBP1`, `HUBP2`, and `HUBP3` core hub pipe macros describe surface configuration, address/tiling geometry, primary/secondary viewport starts and dimensions for luma and chroma, request-size setup, hub pipe blank/disable/underflow/status controls, clock control, VMPG/debug registers, and DCFCLK/DPPCLK measurement windows. `HUBP3` is complete for the core hubp block in this chunk.
- `HUBPREQ1`, `HUBPREQ2`, and the visible part of `HUBPREQ3` define request-side plane programming fields: pitch, VMID, primary/secondary surface addresses, meta-surface addresses, TMZ/DCC/stereo surface control, flip control/status/interrupt fields, in-use and earliest-in-use addresses, request expansion modes, TTU/QoS controls, DM data VM status, VM aperture and L1 TLB controls, destination timing, prefetch/vblank/flip/nominal delivery parameters, cursor delivery settings, and request memory power controls. `HUBPREQ3` stops at `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL`.
- `HUBPRET1` and `HUBPRET2` macros define return-side DET and read-line register fields: DET buffer base address, 3-to-2 packing disable, crossbar source selection, return memory power force/disable/status, read-line control and value registers, vblank/read-line interrupt mask/type/clear/status fields, and line/vblank status fields.
- `CURSOR0_1` and `CURSOR0_2` macros define per-hubp cursor and DM data fields: cursor enable/mode/magnify/pitch/lines-per-chunk, surface address, size, position, hot spot, stereo offset, destination offset, cursor memory power state, DM data address/control/QoS/status, and software DM data payload fields.

These constants are consumed by register tables rather than by direct calls. In DCN301 resource setup, `HUBP_REG_LIST_DCN30(id)` builds per-instance register addresses while `HUBP_MASK_SH_LIST_DCN30(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN30(_MASK)` populate `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask`.

## Control Flow And Structure

There is no runtime control flow in this header. The meaningful structure is generated ordering by hardware block and pipe instance:

- Lines 9869-9923 finish visible `DC_PERFMON6` perfmon control/value macros from the preceding block.
- Lines 9928-10114 define `HUBP1` core surface, tiling, viewport, request-size, hubp control, clock/debug, and measurement fields.
- Lines 10115-10528 define `HUBPREQ1` request-side surface address, flip, VM, TTU/QoS, DLG/prefetch/vblank/flip/nominal timing, cursor-setting, and memory-power fields.
- Lines 10529-10635 define `HUBPRET1` return-side DET, memory-power, read-line, and interrupt fields.
- Lines 10636-10739 define `CURSOR0_1` cursor and DM data fields.
- Lines 10740-10873 define `DC_PERFMON7` for the pipe-1 perfmon block.
- Lines 10878-11064, 11065-11478, 11479-11585, and 11586-11689 repeat the same core/request/return/cursor schema for pipe instance 2.
- Lines 11690-11823 define `DC_PERFMON8` for the pipe-2 perfmon block.
- Lines 11828-12014 define `HUBP3` core fields, and lines 12015-12383 begin `HUBPREQ3`, ending inside request memory power control.

The repeated instance pattern is the main control-flow substitute. Common DCN 3.x hubp code can execute the same register operations for each pipe while selecting instance-specific offsets and identical field positions.

## State And Invariants

- Every visible field is represented by a shift and a mask pair. Masks are 32-bit literals with an `L` suffix; field width is inferred from the mask. Chunk boundaries split some pairs or groups outside this range, especially around `DC_PERFMON6` and `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL`.
- Hardware state is split across multiple logical surfaces: primary/secondary, luma/chroma, and surface/meta-surface addresses. Address registers use low/high parts and must be updated in the ordering expected by hubp code.
- `DCSURF_SURFACE_CONTROL` combines state for TMZ, DCC enable, DCC independent block fields, and stereo primary/secondary surfaces. Callers must keep these fields consistent with the programmed address type and tiling/DCC metadata.
- `DCSURF_FLIP_CONTROL` and `DCSURF_FLIP_CONTROL2` hold flip type, stereo sync mode, pending/update-lock status, GSL enable, and triple-buffer enable. These are stateful fields used by page-flip sequencing and debug state reads.
- `DCHUBP_CNTL` carries active hardware state such as blanking, disable, no-outstanding-request, VTG select, TTU mode, timeout status/clear/interrupt enable, underflow status/clear, and vready timing behavior.
- `HUBPREQ*_DCN_DMDATA_VM_CNTL`, `CURSOR0_*_DMDATA_*`, and VM aperture/TLB fields bind hubp requests to VM and DM data behavior. Status and clear bits are write/read hardware latches rather than plain storage.
- Timing/QoS state is represented by DLG, TTU, prefetch, vblank, flip, nominal, per-line delivery, ref-to-pixel frequency, and cursor delivery fields. Their numerical values are calculated elsewhere and only encoded here.
- Memory power control/status appears in hubpreq, hubpret, and cursor blocks. Force/disable fields and status fields should be treated as hardware state-machine controls, not independent software flags.

## Dependencies

- The matching DCN 3.0.1 offset header, `dcn_3_0_1_offset.h`, supplies register addresses. This chunk only supplies bit positions and masks.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this header and constructs `hubp_regs`, `hubp_shift`, and `hubp_mask` using `HUBP_REG_LIST_DCN30(id)` and `HUBP_MASK_SH_LIST_DCN30(...)`; `dcn301_hubp_create()` passes those tables to `hubp3_construct()`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h` defines the DCN30 hubp register-field lists that reference many of these generated names through `HUBP_SF(...)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c` is the principal runtime consumer for this family: it programs VM aperture registers, surface flips and addresses, tiling, DCC, DM data, deadline/setup registers, and reads back state using `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_READ`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` also includes `dcn_3_0_1_sh_mask.h` for DCN301 DMUB common register field masks/shifts, although the hubp fields in this chunk are primarily used by display core resource/hubp code.
- Semantic enums and calculated values are external: surface pixel formats, swizzle/tiling modes, rotation, DCC block sizes, VMID/TMZ policy, QoS/TTU/DLG calculations, and interrupt routing live in display core code or hardware definitions outside this generated header.

## Risks

- Generated ABI risk: these values are hardware bitfield contracts. A wrong shift or mask compiles cleanly but can corrupt adjacent register fields or program incorrect hardware behavior.
- Instance-copy risk: pipe instances 1, 2, and 3 are nearly identical. Generator or manual drift can be difficult to detect because names differ mainly by numeric instance.
- Chunk-boundary risk: the start omits earlier `DC_PERFMON6` context, and the end cuts off `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` before its masks and follow-on status/timing fields.
- Register sequencing risk: address programming depends on high-before-low ordering and on surface update lock/flip semantics implemented outside this header. The constants alone do not enforce safe sequencing.
- Status/ack/clear risk: underflow, timeout, flip interrupt, perf counter interrupt, DM data VM fault/underflow/late/done, and read-line interrupt fields have hardware latch semantics. Treating them as ordinary read/write bits can lose events or leave interrupts asserted.
- DCC/TMZ/meta-surface risk: fields for encrypted surfaces, DCC enable, and metadata addresses must match plane memory layout. Inconsistent values may cause display corruption, memory faults, or stale metadata use.
- Power-state risk: hubpreq, hubpret, and cursor memory power controls can affect request, DET, cursor ROB, and page-table/meta memory availability. Misprogramming force/disable bits can break fetches even when address and timing fields are correct.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON6` block begins before line 9869; this chunk only sees the tail of `PERFMON_CNTL` and later `DC_PERFMON6` perfmon value/control fields.
- `HUBP0`, `HUBPREQ0`, `HUBPRET0`, and `CURSOR0_0` definitions used as template names in `HUBP_MASK_SH_LIST_DCN30(...)` are outside this chunk.
- `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` starts at line 12383 but its shift/mask definitions continue in the following chunk, along with `HUBPREQ3_HUBPREQ_MEM_PWR_STATUS`, later `HUBPREQ3` vblank/flip parameters, `HUBPRET3`, `CURSOR0_3`, and the next perfmon block.
- Register offsets, base index definitions, and address block base mappings live in `dcn_3_0_1_offset.h` and related IP offset headers, not in this shift/mask slice.
- Runtime behavior for programming and reading these fields is in DCN hubp/resource code. This chunk does not define ordering, enum meanings, reset defaults, or hardware side effects.
