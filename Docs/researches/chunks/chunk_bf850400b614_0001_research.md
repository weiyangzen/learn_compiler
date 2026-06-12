# Chunk Research: chunk_bf850400b614_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`  
Line range: 1-5156

## Scope And Role

This chunk is the opening 5,156 lines of the generated-style AMDGPU GMC 8.1 register bitfield mask header. It starts the file banner and include guard, then defines `*_MASK` and `*__SHIFT` preprocessor constants for memory-controller, hub, VM, RPB, and XPB registers.

The chunk contains no functions, structs, enums, or storage definitions. Its role is to provide symbolic bitfield encodings used by GMC 8.1 register programming code after including the matching register-offset header, usually `gmc_8_1_d.h`.

Major register families covered here:

- `MC_CONFIG`, `MC_CG_CONFIG`, `MC_CONFIG_MCD`, and `MC_CG_CONFIG_MCD` write/read enable and indexed-access fields.
- `MC_ARB_*` arbitration, aging, ECC/GECC, replay, refresh, timing, GRUB, power-management, and performance fields.
- `MC_CITF_*` client-interface credits, return mode, watermarks, clock-gating, and local read/write client controls.
- `MC_HUB_*` read-request, write-data-path, write-return, client throttling, credits, busy/idle status, and per-client hub path controls.
- `MC_RPB_*` request path buffer ordering, queue, arbitration, write-combine, performance counter, and TCI controls.
- `MC_SHARED_*`, `MC_RD_GRP_*`, and `MC_WR_GRP_*` channel maps, remaps, virtualization reset/active function fields, blackout controls, and client group maps.
- `MC_VM_*` framebuffer/aperture registers, DC write hit regions, L1 TLB controls/status, and MB/MD TLB debug fields.
- `MC_XPB_*` crossbar/router source apertures, destination maps, client-location-group configs, P2P BARs, peer system BARs, interface status/configuration, pipe status, reset/stall controls, sticky status, and performance knobs.

The line range ends after `MC_XPB_CLG_CFG29__LB_TYPE__SHIFT`; the rest of `MC_XPB_CLG_CFG29` and subsequent XPB definitions continue outside this chunk.

## APIs And Macro Surface

The "API" exposed by this chunk is entirely macro-based. For each visible bitfield, the header provides a mask constant and a shift constant using the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these with register offsets and register access helpers, for example by clearing `FIELD_MASK` bits, shifting a value by `FIELD__SHIFT`, and ORing the masked result into a 32-bit register value. The constants are not typed; the C preprocessor substitutes integer literals such as `0xff`, `0x80000000`, or `0xffffffff`.

Representative macro groups:

- `MC_CONFIG__MCDW_WR_ENABLE_MASK` through `MC_CONFIG__MCC_INDEX_MODE_ENABLE__SHIFT` configure write lanes, read enable, and indexed access.
- `MC_ARB_GECC2_STATUS`, `MC_ARB_GECC2_MISC`, `MC_ARB_GECC2_DEBUG`, and `MC_ARB_GECC2_DEBUG2` expose ECC status, clear, replay, and injection/debug fields.
- `MC_ARB_RTT_*`, `MC_ARB_CAC_CNTL`, `MC_ARB_DRAM_TIMING*`, and `MC_ARB_RFSH_*` cover training, calibration, timing, and refresh controls.
- `MC_CITF_CREDITS_*`, `MC_CITF_INT_CREDITS*`, and `MC_CITF_RET_MODE` describe credit accounting and return ordering between the client interface and arbiter.
- `MC_HUB_RDREQ_*` and `MC_HUB_WDP_*` provide repeated per-client throttling fields such as `ENABLE`, `PRESCALE`, `BLACKOUT_EXEMPT`, `STALL_MODE`, `STALL_OVERRIDE`, `MAXBURST`, `LAZY_TIMER`, `STALL_OVERRIDE_WTM`, and optional bypass/VM-bypass/priority fields.
- `MC_VM_FB_LOCATION`, `MC_VM_AGP_*`, `MC_VM_SYSTEM_APERTURE_*`, `MC_VM_DC_WRITE_*`, and `MC_VM_MX_L1_TLB_CNTL` describe memory aperture and VM translation controls.
- `MC_XPB_RTR_SRC_APRTR*`, `MC_XPB_RTR_DEST_MAP*`, `MC_XPB_XDMA_RTR_*`, `MC_XPB_P2P_BAR*`, and `MC_XPB_PEER_SYS_BAR*` define routing and peer-to-peer address mapping fields.

This header is included by multiple AMDGPU/PowerPlay/display source files, including `gmc_v8_0.c`, `vi.c`, `dce_v10_0.c`, `sdma_v3_0.c`, several `*_smumgr.c` files, and BACO code. Actual register addresses and higher-level register access helpers are outside this file.

## Control Flow

There is no runtime control flow. The only compile-time structure visible in this chunk is the include guard:

- `#ifndef GMC_8_1_SH_MASK_H`
- `#define GMC_8_1_SH_MASK_H`

No conditional feature branches, generated loops, or inline helpers appear in this chunk. Runtime control flow is external: driver code chooses when to read, modify, and write hardware registers using these masks and shifts.

Important implied control patterns in consumers:

- Read-modify-write paths use a mask to preserve unrelated bits in a register.
- Field encoders must shift values by the paired `__SHIFT` before applying or comparing against the paired mask.
- Status and clear fields, especially ECC/status and sticky/W1C-style fields, require register-specific write semantics from the hardware documentation; this header only names bit positions.

## State And Mutability

This chunk defines no C objects and owns no runtime state. The state represented by the macros lives in GPU registers:

- Arbiter state includes read/write group aging, replay, refresh, busy, power, timing, ECC, and GRUB arbitration controls.
- CITF/hub state includes credits, stalls, outstanding transaction status, per-client limits, bypass controls, and idle/busy flags.
- VM state includes framebuffer and AGP apertures, default aperture address, TLB enable/invalidate/debug bits, and L2 credit fields.
- Shared state includes channel mapping/remapping, virtual-function enable/reset/active-function fields, blackout controls, and MCD enable/clock-gating setup.
- XPB state includes routing apertures, destination maps, peer BAR validity/address fields, P2P BAR controls, interface credits/status, pipe fullness, sticky status, and sub-block reset/stall bits.

Mutability is entirely through hardware register writes performed elsewhere. Some named fields indicate special write behavior, such as `*_CLEAR*` fields, `MC_XPB_STICKY_W1C__BITS`, invalidation bits in TLB debug registers, and reset/stall bits in `MC_XPB_SUB_CTRL`; this chunk does not encode those semantics beyond naming and bit placement.

## Dependencies

Direct dependencies are minimal because the file is pure preprocessor data:

- A C/C++ preprocessor capable of expanding `#define` constants.
- Include-order discipline so consumers include the correct GMC 8.1 mask header alongside matching GMC 8.1 register offset definitions.
- Hardware-specific register access code that knows which registers are valid for each ASIC and how read/write side effects behave.

Cross-file dependencies visible from include usage:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c`, `vi.c`, `amdgpu_amdkfd_gfx_v8.c`, and `sdma_v3_0.c` include this header for VI/GMC v8 register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/...` SMU manager and BACO files include it for power-state, reset, and memory-controller control sequences.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c` and `amdgpu/dce_v10_0.c` include it for display/compression-related memory controller fields.
- The full header continues after this chunk and eventually closes the include guard; this chunk alone is not a complete standalone header.

## Risks And Maintenance Notes

These definitions are low-level hardware contracts. Incorrect masks, shifts, or register-family pairing can silently corrupt adjacent fields during read-modify-write sequences.

The macros are untyped integer literals. Consumers must be careful with `0x80000000` and `0xffffffff` values in signed arithmetic contexts, and should generally operate on unsigned 32-bit register values.

Many register layouts are highly repetitive across clients (`MCDW` through `MCDV`, `SDMA0/1`, `VCE0/1`, `UVD`, `HDP`, `ISP`, `VP8`, and others). Copy/paste mistakes in consumers are easy because similar fields sometimes differ subtly, such as optional `VM_BYPASS`, `URG_BYPASS_AVAIL_OVERRIDE`, `PRIORITY_DISABLE`, or different credit widths.

Reserved/debug/TBD fields are exposed as masks, for example `DEBUG_RSV`, `RSVD*`, `TBD_FIELD`, and generic `FIELDNAME*`. Production code should avoid writing arbitrary values to those fields unless the relevant ASIC documentation or existing programming sequence requires it.

Status and clear fields share registers in several places. For example, GECC status registers include both status and clear bitfields; sticky/W1C fields appear in XPB. Treating these like normal read-write configuration bits can clear errors or trigger side effects.

The chunk boundary is in the middle of a repeated XPB CLG definition. Research or tooling that only consumes lines 1-5156 will see `MC_XPB_CLG_CFG29` partially defined; complete parsing requires the next chunk.

## Unresolved Cross-Chunk References

The following visible definitions continue outside this chunk:

- `MC_XPB_CLG_CFG29` begins at lines 5153-5156 but still needs `P2P_BAR`, `HOST_FLUSH`, and `SIDE_FLUSH` mask/shift definitions from the next lines.
- The full sequence of `MC_XPB_CLG_CFG30`, `MC_XPB_CLG_CFG31`, extra read CLG configuration, and later XPB registers is outside this chunk.
- The include guard close (`#endif`) is outside this chunk.
- Any register offset definitions, ASIC-specific register programming sequences, and helper macros that consume these masks are outside this file and should be covered by the relevant source-file or header reports.
