# Chunk Research: chunk_3c02f76d94aa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`  
Line range: 1-5206

## Scope Summary

This chunk is the opening 5,206 lines of the generated-style GMC 7.1 register bitfield mask header. It contains the license block, include guard, and roughly 5,181 `#define` entries for register field masks and shifts. The exported API is entirely preprocessor constants following the pattern:

- `REGISTER__FIELD_MASK`
- `REGISTER__FIELD__SHIFT`

There are no C functions, structs, enums, inline helpers, includes, conditional feature branches, or executable statements in this chunk. Consumers are expected to combine these constants with register offsets from adjacent ASIC register definition headers and with driver register read/write helpers elsewhere in the AMDGPU DRM tree.

## API Surface In This Chunk

The chunk exposes bit layout constants for a broad part of the GMC 7.1 memory-controller register space. The visible register families include:

- `MC_CONFIG` and `MC_CG_CONFIG` fields for enabling memory controller data paths, channel/write enables, read enables, SRBM/indexed access, and clock-gating indexing.
- Large `MC_ARB_*` groups for memory arbitration, DRAM timing, refresh, aging, watermarking, replay, ECC/GECC, read/write return credits, busy status, power management, address swizzling, bank mapping, hashing, rank/timing controls, channel arbitration, and performance IDs.
- `MC_CITF_*`, `MC_RD_*`, and `MC_WR_*` groups for client interface controls, DAGB delay, credits, traffic classes, read/write group assignment, local/global group mappings, stalling, lazy timers, blackout exemptions, and CITF performance monitor fields.
- `MC_HUB_*` groups for hub power, clock gating, status, idle status, read-request paths, write data path paths, bypass/global controls, endpoint-specific request and write-data queues, credits, backpressure, and hub-side client blocks such as `SDMA`, `HDP`, `RLC`, `VCE`, `UVD`, `VMC`, `SMU`, `ACPG`, `ACPO`, `ISP`, and MCD channels.
- `MC_RPB_*` groups for request path buffer configuration, BIF/PCIe ordering, queue selection, write combining, queue CID programming, performance counter control/status, and TCI controls.
- `MC_SHARED_*`, `MC_RD_GRP_*`, and `MC_WR_GRP_*` groups for channel mapping/remapping and read/write client grouping.
- `MC_VM_*` groups for framebuffer and AGP aperture locations, system aperture defaulting, DC write hit regions, L1 TLB debug/status fields, TLB controls, steering, and aperture-related address fields.
- `MC_XPB_*` groups for crossbar/path buffer routing apertures, destination maps, cache line gather configuration, local-buffer compare/mask fields, uncacheable thresholds, write-combine buffers, peer-to-peer BAR configuration, peer system BARs, sticky status, interface status/configuration, pipe status, sub-control, and later `CLG_CFG` instances.
- `MC_XBAR_*` groups for address decode, remote request enable, request/return credits, channel remap, two-channel configuration, arbitration, performance monitor thresholds/results, and spare fields.
- Generic performance counter low/high and configuration registers for `MC_CITF`, `MC_HUB`, `MC_RPB`, `MC_MCBVM`, `MC_MCDVM`, `MC_VM_L2`, `MC_ARB`, and `ATC`.

All macros are numeric constants. Most registers have one `_MASK` and one `__SHIFT` macro per field; full-register fields use masks such as `0xffffffff` with shift `0x0`. Repeated register families use the same internal field layout across numbered instances, for example `MC_XPB_CLG_CFG0` through `MC_XPB_CLG_CFG36`, `MC_HUB_PERFCOUNTER0_CFG` through `MC_HUB_PERFCOUNTER3_CFG`, and similar performance-counter blocks.

## Control Flow

There is no runtime control flow. The only preprocessor control flow visible is the include guard:

- `#ifndef GMC_7_1_SH_MASK_H`
- `#define GMC_7_1_SH_MASK_H`

The closing `#endif` is not in this chunk. Because this chunk is only the first segment of the full header, the include guard remains open at line 5206 and must be resolved by later chunks.

At build time, including this header makes all visible mask and shift constants available to translation units. No macros in this range expand to expressions with side effects, statements, or other macro calls.

## State And Hardware Semantics

This header does not own software state. Its constants describe hardware register state that other driver code can read, write, mask, shift, and compose. The state represented by this chunk is memory-controller state, including:

- Channel and memory data path enablement for MCD channels `MCDW`, `MCDX`, `MCDY`, `MCDZ`, `MCDS`, `MCDT`, `MCDU`, and `MCDV`.
- Arbitration state for read/write priority, group weights, aging rates, refresh handling, timing windows, DRAM geometry, replay behavior, busy flags, return credits, and power-management overrides.
- ECC and GECC state, including correctable/uncorrectable status and clear bits, FED status, RMW read error status, replay behavior, and debug injection controls.
- Hub read request and write data path state, including per-client watermarks, bypass controls, available/full flags, deadlock warnings, global request/return credits, and per-client routing controls.
- VM aperture state, including framebuffer base/top, AGP top/bottom/base, system aperture logical page numbers, DC write hit regions, L1 TLB controls/debug/status, and steering.
- Crossbar and XPB state for routing windows, peer-to-peer BARs, peer system BARs, client gather routing, cache line gather configuration, interface/pipe status, and credit accounting.
- Performance counter state, including low/high counter words, compare values, selector ranges, modes, enable bits, clear bits, and threshold/result registers.

The masks and shifts are tightly coupled to hardware bit positions. A single incorrect constant can cause register writes to modify the wrong field, leave required bits unchanged, or misdecode status.

## Dependencies

Visible direct source dependencies are minimal:

- The chunk has no `#include` directives.
- The exported constants depend only on the C preprocessor and fixed-width integer literal handling by the compiler.
- The values implicitly depend on the GMC 7.1 hardware register specification and on matching register-offset definitions outside this chunk.
- The naming convention implies pairing with other AMD ASIC register headers, especially a register-address header for the same GMC version. This chunk alone does not provide register addresses, only bitfield masks and shifts.

Downstream code must supply the actual register offsets, MMIO access functions, and helper macros used to write `(value << SHIFT) & MASK` style fields.

## Risks And Edge Cases

- Generated header drift is the primary risk. These constants likely mirror hardware documentation; manual edits or partial regeneration can silently break low-level register programming.
- The line range ends in the middle of a repeated performance-counter block. `MC_MCBVM_PERFCOUNTER3_CFG` is incomplete in this chunk: only `PERF_SEL` and `PERF_SEL_END` mask/shift pairs are visible by line 5206. Its `PERF_MODE`, `ENABLE`, and `CLEAR` fields are expected to continue in the next chunk based on the preceding `*_PERFCOUNTER*_CFG` pattern.
- The include guard is opened but not closed in this chunk, so syntax completeness depends on later chunks.
- Many register families are repeated with near-identical layouts. Copy, generation, or review mistakes are easy to miss because differences are often only instance numbers or client names.
- Some fields cover reserved/debug bits, for example `RSV_*`, `DEBUG_RSV`, `TBD_FIELD`, spare registers, sticky fields, and debug controls. Driver code should avoid assuming stable public behavior for those fields unless supported by the hardware spec.
- Several macros expose write-clear, clear, sticky, status, or error-control fields. Misusing status and clear bits can drop hardware error evidence or trigger unintended state transitions.
- Large full-width masks such as `0xffffffff` are untyped integer constants. Consumers should cast or use unsigned-safe helper macros where required to avoid signedness warnings or truncation in narrower contexts.
- The presence of power, blackout, stutter, refresh, and clock-gating fields means register programming order matters in consumers, even though this header itself contains no ordering logic.

## Unresolved Cross-Chunk References

- Later chunks must provide the remainder of this header, including the closing include guard and the continuation of `MC_MCBVM_PERFCOUNTER3_CFG`.
- Later chunks may define the rest of the generic performance-counter families, VM L2 fields, ATC fields, and any remaining GMC 7.1 register bitfield families not visible in lines 1-5206.
- The actual register addresses are not visible here. They must be resolved from companion headers or source files outside this chunk.
- The semantic meaning of many numeric encodings, such as arbitration modes, TLB system access modes, peer BAR sizes, performance counter modes, and destination selections, is not defined in this header. That interpretation must come from hardware documentation or consumer code in other chunks/files.
