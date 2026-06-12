# Chunk Research: chunk_762fc158fe3c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`
Line range: 1-5195

## Scope

This chunk is the opening slice of the generated GMC 8.2 register bitfield header. It contains the AMD MIT-style license, opens the `GMC_8_2_SH_MASK_H` include guard, and defines `*_MASK` and `*__SHIFT` preprocessor constants for memory-controller, hub, VM, XPB, and XBAR registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, includes, or executable statements. The visible definitions cover complete early GMC blocks through most of `MC_XBAR_ARB_MAX_BURST`; the chunk stops on `MC_XBAR_ARB_MAX_BURST__WR_PORT2_MASK`, with that field's shift and the remaining fields continuing after line 5195.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The mask macros encode the register bit mask for a field, while the shift macros encode the least-significant bit position used by register packing/unpacking helpers.
- Lines 1-5195 contain 5,170 `#define` directives, including the include guard. Most field definitions are emitted as mask/shift pairs; the count is odd because line 5195 is a mask whose matching shift is outside this chunk.
- Numeric values are 32-bit bitfield constants, commonly single-bit flags, packed byte/nibble fields, or full-register masks such as `0xffffffff`.
- Naming is part of the compile-time API. Consumers reference these macros directly or through token-pasting register-list macros.

Major visible register families include:

- `MC_ARB_*`: memory-controller arbitration configuration, atomic/snoop groups, aging, return credits, GECC/ECC status and debug, GRUB priority/realtime policy, RTT training/debug, CAC, DRAM timing, watermarks, refresh, power management, list management, replay, busy status, and burst timing.
- `MC_CITF_*`, `MC_RD_*`, and `MC_WR_*`: client interface controls, credit pools, DAGB delays, read/write traffic-class throttling, group mappings, WTM decrement controls, and performance-monitor result fields.
- `MC_HUB_*`: hub miscellaneous power/clock/status controls, WDP and RDREQ status/control/credit/watermark blocks, global/bypass paths, idle and atomic idle status, and repeated per-client RDREQ/WDP/WRRET definitions for MCDW/MCDX/MCDY/MCDZ/MCDS/MCDT/MCDU/MCDV, SIP, SDMA, HDP, RLC, SEM, VCE/VCEU, UMC, UVD, DMIF, MCIF, VMC, ACP, SAMMSP, VP8, ISP, XDMA/XDMAM, IH, XDP, SH, and SMU paths.
- `MC_RPB_*`: request path buffer configuration, interface controls, arbitration/switching, CID queues, performance counter controls/status, and TCI controls.
- `MC_SHARED_*` and `MC_VM_*`: shared channel maps/remaps, virtual-function and reset controls, active function ID, framebuffer/AGP/system aperture locations, VM DC write hit regions, L1 TLB debug/status, and L2 arbiter credit fields.
- `MC_XPB_*`: cross-partition bridge router source apertures, destination maps, CLG configuration blocks, loopback address, uncorrectable thresholds, write-combine buffer status/config, peer-to-peer BAR maps and deltas, peer system BARs, clock gating, interface status/config, pipe status, sub-control, sticky status, and performance knobs.
- `MC_XBAR_*`: crossbar address decoding, remote flag, write/read request credits, read/write return credits, priority return credits, channel tri-remap, two-channel selection, arbitration flags, and the beginning of max-burst port fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMDGPU and display code when building register tables or programming MMIO registers.

The typical consuming flow is:

1. A C file includes `gmc/gmc_8_2_sh_mask.h` alongside the matching offset header, such as `gmc_8_2_d.h` or local display register-list headers.
2. Register table macros store a register offset plus selected mask/shift values in per-block tables.
3. MMIO helper code reads a register, clears bits with `<FIELD>_MASK`, packs a value using `<FIELD>__SHIFT`, and writes the updated value back.
4. Status paths reverse that process by masking and shifting a register value into a decoded field.

Within this chunk, direct visible consumers include the DCE100/DCE110 display resource tables, which use `MC_HUB_RDREQ_DMIF_LIMIT__ENABLE__SHIFT` and `MC_HUB_RDREQ_DMIF_LIMIT__ENABLE_MASK` to initialize memory-input DMIF limit field metadata.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout. Consumers use them to modify memory-controller and hub hardware state through MMIO.
- Affected hardware state includes memory-channel write/read enablement, arbitration policy, urgent/promote/realtime scheduling, ECC/GECC status clear and debug injection, refresh and power-management behavior, traffic credits and watermarks, hub RDREQ/WDP/WRRET routing, VM aperture/TLB state, virtual function controls, XPB peer/P2P routing, and crossbar credits/arbitration.
- Status masks expose observable state such as busy, idle, outstanding request, error/deadlock warning, availability, FIFO/fullness, sticky, and ECC status bits.
- Because mask and shift constants are paired externally by name, a mismatch between one field's mask and another field's shift can corrupt unrelated bits while compiling cleanly.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c`.
- The matching register-address dependency is the GMC 8.2 offset/definition header family under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/`, especially headers that define `mm<REGISTER>` names used with these field masks.
- Display consumers combine this header with DCE/DCE11 register-list macros and register helper infrastructure to fill `dce_mem_input_shift` and `dce_mem_input_mask` tables.
- AMDGPU consumers combine these constants with SRBM/MMIO register access helpers in the gfx and virtualization code paths.
- Neighbor generated headers such as `gmc_8_1_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_7_0_sh_mask.h`, and `gmc_6_0_sh_mask.h` define related ASIC revisions but are separate hardware contracts.

## Risks And Invariants

- Exact generated bit layout is the main invariant. Changing one mask or shift can silently direct later read-modify-write logic to the wrong bits.
- Mask/shift pairs must remain paired by exact register and field name. This chunk intentionally ends with an incomplete pair: `MC_XBAR_ARB_MAX_BURST__WR_PORT2_MASK` at line 5195 has its `__SHIFT` on line 5196 outside the requested range.
- The include guard opens in this chunk and closes later in the file, so lines 1-5195 are not a standalone complete header.
- Repeated per-client blocks are intentionally similar but not always identical. For example some VCE/UMC/UVD fields add `VM_BYPASS`, ACP/ISP blocks add priority/stall-filter fields, and MCD channel blocks use credit layouts distinct from generic clients.
- Many fields are hardware status or clear bits, including ECC/GECC clear bits and sticky/status bits. A bad mask in write-one-to-clear or status-clear logic could clear the wrong condition.
- Reserved/debug fields such as `DEBUG_RSV`, `RSVD*`, and `TBD_FIELD` are still part of the generated API; treating them as free space would be unsafe without hardware documentation.
- Full-width and high-bit masks rely on unsigned 32-bit handling by consumers. Signed intermediate types or narrow casts could mishandle masks such as `0x80000000` or `0xffffffff`.
- Manual edits are high risk because this is generated hardware register data. Regeneration from the authoritative register database is safer than hand-editing unless a hardware erratum explicitly requires a local correction.

## Unresolved Cross-Chunk References

- The rest of `gmc_8_2_sh_mask.h` after line 5195 contains the missing `MC_XBAR_ARB_MAX_BURST__WR_PORT2__SHIFT`, `WR_PORT3` mask/shift, additional XBAR FIFO/remote/performance/debug fields, later GMC definitions, and the closing include guard.
- Absolute register offsets are not defined in this chunk. They require the matching GMC 8.2 address headers and local `mm<REGISTER>` register-list context.
- Runtime behavior is outside this header in AMDGPU gfx/virtualization code and display DCE/DCE11 memory-input, compressor, and resource implementations.
- The generator source or hardware register database that explains ordering, reserved fields, and ASIC-specific differences is not visible here.
- Cross-ASIC equivalence cannot be assumed from similarly named fields in `gmc_8_1_sh_mask.h`, `gmc_7_1_sh_mask.h`, or older headers; confirming compatibility requires the corresponding ASIC code paths or register database.
