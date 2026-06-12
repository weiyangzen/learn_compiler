# Chunk Research: chunk_7a237e528950_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 4889-7560

## Scope

This chunk is a generated AMD DCN 4.1.0 shift/mask header slice. It contains C preprocessor `#define` constants for register bitfield shifts and masks, grouped by comment labels and `addressBlock` markers. It has no functions, structs, enums, inline helpers, executable statements, or include-guard transitions in this range.

The slice starts in the middle of the `MCIF_WB_BUF_1_STATUS` mask group, after the corresponding shift definitions and earlier masks were emitted in the previous chunk. It ends in the middle of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, with only the `REFCYC_PER_REQ_DELIVERY` shift visible before the remainder continues in the next chunk.

Visible hardware areas include MCIF writeback buffer status/address/control fields, MMHUBBUB warmup and memory-power controls, HDA/Azalia controller and codec fields, DCHUBBUB arbitration/watermark/VM/return-path fields, HUBP0 surface/request/cache/MALL controls, and the start of HUBPREQ0 surface-address/flip/TTU fields.

## APIs And Data Defined

- The public API surface is macro-only: names follow `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,057 visible `#define` lines covering about 480 register labels. Each field generally appears as a shift constant and a mask constant; chunk boundaries create partial exceptions.
- Mask constants use `L`-suffixed hexadecimal literals such as `0x00000001L`, `0xFFFFFFFFL`, and `0xF0000000L`. Shift constants use small hexadecimal bit positions such as `0x0`, `0x10`, and `0x1f`.
- These macros are intended for AMD display register helper macros such as `SF(...)`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and table-building code that paste register and field tokens into the shift/mask names.

Major visible register families:

- `MCIF_WB_*`: writeback buffer status, buffer manager status/control, Y/C buffer addresses and high address bits, luma/chroma sizes, resolutions, arbitration control, p-state/security/self-refresh/clock-gater controls, VMID control, and timing-to-urgent fields.
- `MMHUBBUB_*` and `WBIF0_*`: warmup configuration/status/base/region fields, MMHUBBUB min TTO/control/client ID, SMU watermark control, WBIF misc/outstanding counters, memory power state/status, clock gating, soft reset, and DMU interface error status.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, and `AZF0INPUTENDPOINT*`: HDA/Azalia clocking, DTO, DMA, CRC, soft reset, memory power, root codec parameters and controls, stream index/data windows 0-15, endpoint index/data windows 0-7, and input endpoint index/data windows 0-7.
- `DCHUBBUB_ARB_*`: outstanding request limits, saturation/QoS force, DRAM state control, USR retraining, A/B watermark sets for urgency, self-refresh, UCLK/FCLK p-state changes, fractional urgent bandwidth, watermark change control, MALL control, timeout enable, and global timer control.
- `DCHUBBUB_*` non-arbitration groups: surface check addresses, VTG controls, soft reset, clock/DCFCLK control, performance measurement controls, control/status, timeout detection/interrupts, SDPIF configuration/security/noalloc/datafetch/rate-limit fields, memory power, MCACHE invalidation, return-path CRC/DCC/compbuf/DET/debug fields, and decomp/status fields.
- `DCN_VM_*`: framebuffer/AGP/local HBM aperture fields, VM request physical fields, local HBM lock control, contexts 0-15 page table depth/block-size/base/start/end fields, default address fields, and VM fault control/status/address fields.
- `HUBP0_*`: surface format, address and tiling configuration, viewport geometry for primary/secondary and chroma planes, request size configuration, hubp control/status bits, clock gating/status, VMPG/MALL/subVP/MCACHE ID configuration, measurement windows, and MALL status.
- `HUBPREQ0_*`: surface pitch, VMID, primary/secondary Y/C addresses, surface control, flip control/interrupt/status fields, in-use and earliest-in-use address/VMID fields, expansion modes, TTU QoS/global controls, and TTU delivery controls for surface/cursor streams.

## Control Flow

There is no direct runtime control flow in this chunk. The effective flow is compile-time token binding followed by runtime MMIO access in other display driver code:

1. A DCN 4.1.0 implementation file includes this generated shift/mask header together with the matching register offset header.
2. Register table macros or field macros paste a register token and field token into these `__SHIFT` and `_MASK` names.
3. Runtime helpers read, write, or update MMIO registers using the offset from the companion header and the bitfield geometry from this header.
4. Hardware state changes occur in the consuming code, not here.

Bad values in this file can still alter control behavior indirectly. For example, an incorrect `DCHUBBUB_ARB_WATERMARK_CHANGE_REQUEST_MASK` could make watermark update flow poll or clear the wrong bit, and an incorrect `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_UPDATE_LOCK_MASK` could corrupt surface flip sequencing.

## State And Data Effects

- The chunk itself is immutable compile-time data.
- Consumers use these constants to extract or program hardware register fields for display memory requests, writeback, audio, virtual memory, p-state/self-refresh policy, MALL/cache behavior, surface flips, and performance/debug counters.
- Many visible fields are stateful hardware command/status bits: interrupt enables/clears/statuses, soft-reset bits, power-status bits, timeout and underflow status/clear bits, VM fault clear/status fields, surface flip pending/occurred/status bits, MALL in-use/outstanding bits, and buffer active/overflow/lock bits.
- Several fields model split 64-bit or larger addresses through low/high register pairs, such as MCIF writeback Y/C addresses, DCN VM page-table base/start/end addresses, surface in-use addresses, and HUBPREQ primary/secondary surface addresses.
- Repeated blocks encode instance-like state. Examples include MCIF writeback buffers 1-4, VTG controls 0-3, VM contexts 0-15, Azalia streams 0-15, endpoints 0-7, input endpoints 0-7, and HUBP/HUBPREQ instance 0.

## Dependencies

- The companion register offset header for this ASIC is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk supplies bit positions and masks but not MMIO offsets.
- Consumers are AMDGPU display/DC code under `sources/linux/drivers/gpu/drm/amd/display/`, especially register-table definitions and helpers for mmhubbub, writeback, hubbub, hubp/hubpreq, VM, power management, audio/Azalia, and debug/performance code.
- Field-access helper macros in the display driver depend on the naming contract. Macros such as `SF(...)`, `REG_GET`, `REG_SET`, and `REG_UPDATE` expect exact token names and exact `__SHIFT`/`_MASK` suffixes.
- Hardware semantics are external to the header. The file exposes bitfield layout but does not explain legal values, reset values, access type, write-one-to-clear behavior, ordering requirements, or clock/power preconditions.
- The layout appears generated from an ASIC register database; manual edits would be risky unless reconciled against the generator source.

## Risks And Invariants

- Exact macro spelling is an ABI for token-pasting register code. Renaming a register, field, or suffix can break compilation even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. A mask should cover the bit range implied by its shift and field width; inconsistent pairs can silently corrupt adjacent hardware fields.
- Chunk-local pair checks need boundary awareness. `MCIF_WB_BUF_1_STATUS` is partial at the start of this slice, and `HUBPREQ0_DCN_CUR1_TTU_CNTL0` is partial at the end.
- Generated register families are highly repetitive. Copy/paste or generation errors can compile cleanly while affecting only one instance, such as one Azalia stream, VM context, MCIF buffer, or HUBP0/HUBPREQ0 field.
- Several fields are status/clear or interrupt-related. Using a wrong mask on `*_CLEAR`, `*_ACK`, `*_STATUS`, or `*_INT_*` fields can lose hardware events or leave interrupts stuck.
- VM, security, TMZ, and aperture fields are sensitive. Incorrect masks in `DCN_VM_*`, `DCHUBBUB_SDPIF_PIPE_*_SEC_LVL`, `MCIF_WB_SECURITY_LEVEL`, or `HUBPREQ0_DCSURF_SURFACE_CONTROL` can route memory requests with the wrong translation/security attributes.
- Power and clock fields affect hardware liveness. Incorrect masks in `MMHUBBUB_MEM_PWR_*`, `DCHUBBUB_MEM_PWR_*`, `HUBP0_HUBP_CLK_CNTL`, `DCFCLK_CNTL`, and Azalia power/clock controls can cause hangs or unreliable status reads.
- Address split fields must align with consumers' address packing. Many high fields use only 4, 8, 16, or 30 bits, while low fields are often `0xFFFFFFFFL`; consumers must not assume uniform 64-bit masks.
- Some naming quirks appear generated and should not be "corrected" casually, such as `SURFACE_INUSE_RAED_NO_LATCH` and `DCHUBBUB_ARB_DISABL_EXIT_DEEPSLEEP_WHEN_PREFETCH_START_PENDING`.

## Unresolved Cross-Chunk References

- Lines before 4889 contain the opening of the file, include guard, earlier register families, and the missing beginning of `MCIF_WB_BUF_1_STATUS`.
- Lines after 7560 contain the rest of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, subsequent HUBPREQ0 fields such as DMDATA VM, aperture/TLB, prefetch/blank/flip parameter fields, later block instances, and the closing include guard.
- The matching offset values and base-index information are outside this chunk in `dcn_4_1_0_offset.h`.
- The actual call sites that program these fields are outside this header; this chunk alone cannot determine legal programming order, reset sequencing, polling loops, or access permissions.
- The hardware register database or generation scripts are not visible here, so this report cannot validate whether removed/added fields relative to earlier DCN generations are intentional ASIC differences.
