# Chunk Research: chunk_a2e0d4381946_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 7417-9897

## Scope

This chunk is a generated AMD GPU GC 12.1.0 register offset header segment. It contains C preprocessor definitions only: each visible hardware register is exported as a `reg...` offset macro, and almost every register has a paired `reg..._BASE_IDX` macro. There are no functions, structs, enums, variables, includes, or executable statements in this range.

The first lines continue the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` block that began before line 7417, covering the tail of GE/PA debug and status registers. The chunk then spans shader queue, shader export/interpolator, texture, render backend, shader programming, privileged/PF-only controls, user-config graphics registers, and the beginning of compute WGS dispatch registers. It ends inside `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` at `regWGS_COMPUTE_PGM_LO`.

## APIs And Exports

The public API surface is the set of generated register-address macros consumed by AMDGPU register access code. Downstream code can use these symbols with register read/write helpers and companion bitfield shift/mask headers for the same ASIC generation.

Visible exports include 1,201 register macros and 1,200 `_BASE_IDX` macros. The mismatch is because the final visible line is `regWGS_COMPUTE_PGM_LO`; its `_BASE_IDX` companion is just outside the requested range. The most prominent macro families are `PA_*`, `SPI_*`, `CB_*`, `DB_*`, `TCP_*`, `SQ*`, `RMI_*`, `SX_*`, `UTCL1_*`, `WGS_*`, and related GE/VGT/TA/TD/TXA/VC/LDS controls.

Major exported groups:

- Tail of `padec`: `regGE_PA_IF_SAFE_REG`, `regPA_SU_DEBUG_CNTL`, `regPA_CL_CNTL_STATUS`, `regPA_CL_ENHANCE`, `regPA_CL_RESET_DEBUG`, `regPA_SU_CNTL_STATUS`, `regPA_SC_FIFO_DEPTH_CNTL`, `regPA_PH_DEBUG_CNTL`, and `regPA_SC_DEBUG_CNTL`.
- SQ/SQC/SQG controls: shader queue configuration, arbitration, dynamic VGPR, shader cycle counters, host trap status, GL1X status/control, interrupt controls, watchpoint address/control registers, UTCL0 retry/status controls, VMID FED status/clear, PIT controls, indirect index/data, command, timeout, and SQC cache/retry controls.
- SX/SPI shader-interpolator and shader-input controls: SX busy/debug registers, SPI debug/DSM/EDC/readback registers, pixel shader wave ID, scratch status, barycentric controls, attribute/control registers, compute and GS wave controls, and CS crawler configuration.
- TD/TA texture path controls: TD/TA throttling, debug, status, perf counter, and scratch registers.
- DB/CB/render-backend controls: DB debug/mux/perf, Z/stencil FMT/status/debug, CB debug/perf/color backend controls, cache eviction points, RMI-to-backend routing, shader mask/read controls, color buffer target metadata, blend constants, and color-memory info registers.
- RMI and UTCL1 controls: RMI general/broadcast/snoop/crossbar/redundancy controls, RB-to-UTCL1 pipe programming, MCB data, UTCL1 controls, VMID controls, and status.
- Shader program setup under `shdec`: PS/GS/HS program addresses, checksums, resource registers, user data 0-31 arrays, request controls, meshlet controls, and user accumulator registers.
- SPI arbitration and context controls under `spipdec`: arbitration priority, work-class percentages, debug/VMID, compute queue reset, context-save status, and DIDT typemask.
- User-config graphics state under `gfxdec0`: render/depth/stencil state, scissor and viewport arrays, user clip planes, VRS state, viewport scale/offset/Z ranges, shader resource controls, SPI PS inputs, blend constants, render target color/depth/stencil base addresses, SX MRT blend/ROP controls, VGT controls, GE controls, PA state counters, and CB memory info registers.
- PF/VF and PF-only controls: PA/SQ PF/VF virtual function controls, SQ indirect user access, SPI debug/checkpoint/context-save controls, UTCL1 identity-mode controls, TCP invalidation/cache/hash controls, LDS configuration, and SPI per-CU resource reserve programming.
- User-data/trap/dispatch tail: thread-trace userdata, SQC cache control, TA CS BC base address, DB occlusion counters, SPI config/throttle/attribute/WGS launch controls, and the beginning of WGS compute dispatch dimensions/program address setup.

## Address Blocks

The range is organized by generated `// addressBlock:` and `// base address:` comments:

- Continuation before line 7437: tail of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec`, base `0x8800`, with 9 visible register macros from `regGE_PA_IF_SAFE_REG` through `regPA_SC_DEBUG_CNTL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_sqdec`, base `0x8c00`, lines 7437-7560: 60 SQ/SQC/SQG/SP/CC register offsets from `regSQ_CONFIG` through `regSQC_UTCL0_CNTL2`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shsdec`, base `0x9000`, lines 7561-7760: 98 SX and SPI shader/front-end debug, interpolation, and control offsets from `regSX_DEBUG_BUSY` through `regSPI_CS_CRAWLER_CONFIG`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tpdec`, base `0x9400`, lines 7761-7790: 13 TD/TA texture path offsets from `regTD_CNTL` through `regTA_SCRATCH`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_rbdec`, base `0x9800`, lines 7791-7868: 37 DB/CB render-backend debug, perf, and cache offsets from `regDB_DEBUG` through `regCB_CACHE_EVICT_POINTS`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec2`, base `0x9c80`, lines 7869-7876: `regSPI_PQEV_CTRL` and `regSPI_EXP_THROTTLE_CTRL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_rmi_gfx_se_rmidec`, base `0x2e200`, lines 7877-7940: 30 RMI/RB/CC routing and redundancy offsets from `regRMI_GENERAL_CNTL` through `regCC_RMI_REDUNDANCY`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_utcl1dec`, base `0x9fb0`, lines 7941-7952: 4 UTCL1 control/status offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shdec`, base `0xb000`, lines 7953-8246: 145 shader program/user-data offsets for PS, GS/ES, and HS/LS.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec`, base `0xc700`, lines 8247-8290: 20 SPI arbitration, queue reset, and context/debug offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tcpdec`, base `0xca80`, lines 8291-8318: 12 TCP watchpoint address/control offsets for watch slots 0-3.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxdec0`, base `0x28000`, lines 8319-9380: 529 user-config graphics offsets, dominated by PA viewport/scissor/clip/VRS state, CB color target state, DB depth/stencil state, SPI PS input state, and SX/VGT/GE controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_padec`, base `0x2a500`, lines 9381-9454: 35 PF/VF PA/GE/SC controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_sqdec`, base `0x2a780`, lines 9455-9484: 13 PF/VF SQ runtime, debug, and user-indirect controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_spidec`, base `0x2e500`, lines 9485-9516: 14 PF-only SPI debug, checkpoint, and compute wavefront context-save controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_utcl1dec`, base `0x2e600`, lines 9517-9550: 15 PF-only UTCL1 control and identity-mode offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_tcpdec`, base `0x2ef40`, lines 9551-9648: 47 PF-only TCP invalidation, cache, hash-mask, counter, and LDS offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_spidec`, base `0x2f000`, lines 9649-9716: 32 SPI resource reserve and enable offsets for CU 0-15.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_tcpdec`, base `0x2f4c0`, lines 9717-9748: 14 TCP UTCL0 retry/thrashing and TXA/VC congestion controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxudec`, base `0x30000`, lines 9749-9870: 59 user-data/trap/ring/cache/counter/SPI config offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, base `0x31a00`, lines 9871-9897: beginning of WGS compute dispatch setup, 13 visible offsets from `regWGS_COMPUTE_DISPATCH_INITIATOR` through `regWGS_COMPUTE_PGM_LO`.

## Control Flow

There is no runtime control flow. The only "flow" is preprocessor substitution at compile time: including code sees macro names expanded to numeric offsets and base-index constants. Source order follows the generated hardware register map and groups offsets by address-block comments.

The visible address-map order is not globally monotonic by numeric offset because some blocks move between base-index spaces and different base-address windows. For example, the chunk has early offsets around `0x10a0`, then user-config `gfxdec0` offsets restart at `0x0000` with `_BASE_IDX 1`.

## State Model

This chunk models GPU hardware state indirectly. Each `reg...` macro names an MMIO/register offset for GC 12.1.0, and each `_BASE_IDX` macro selects the generated base-index table entry used by AMDGPU register helpers. The first 400 visible `_BASE_IDX` macros are `0`; starting at `regRMI_GENERAL_CNTL_BASE_IDX` and for the later high-base regions, 800 visible `_BASE_IDX` macros are `1`.

The state represented includes:

- Shader queue and scheduler state: SQ/SQC/SQG arbitration, trap/watchpoint, indirect access, wave/PIT/timeout, and UTCL0 retry/status controls.
- Shader program state: PS/GS/ES/HS/LS program address/resource registers, user-data arrays, request controls, accumulators, and meshlet controls.
- Pixel/raster state: PA viewport/scissor arrays, clip rectangles, user clip planes, VRS surfaces/rates, raster config, screen extents, trap-screen registers, and line-stipple state.
- Depth/color backend state: DB depth/stencil read/write bases and controls, occlusion counters, CB color target bases/views/masks/DCC/compression info, blend constants, ROP/blend controls, and cache controls.
- Texture/cache/translation state: TCP watchpoints, invalidation, cache flush/status, cache counters, hash masks, UTCL0 retry controls, UTCL1 identity/control/status, and SQC cache controls.
- Privileged/SR-IOV state: PF/VF PA/SQ controls, PF-only SPI/UTCL1/TCP controls, and SPI CU-level resource reserve controls.
- Compute launch state: WGS dispatch dimensions, start coordinates, thread counts, pipeline/perf enable, and the first program address register.

No duplicate register-offset aliases were visible inside this line range. Some repeated conceptual arrays are represented as distinct macro names, such as viewport/scissor slots 0-15, shader user data 0-31, CB color targets 0-7, TCP watch slots 0-3, SPI resource reserve CU 0-15, and WGS X/Y/Z dimension fields.

## Dependencies

This header fragment depends on the generated AMD GC 12.1.0 register database and naming convention. It does not include other files in this range, but it is normally useful only together with AMDGPU register access macros and the matching `gc_12_1_0_sh_mask.h`-style companion headers that define bit shifts and masks for many of these registers.

The dependency direction is outward: driver implementation code depends on these macros to address hardware registers, while this chunk itself has no C-level type, function, or include dependencies. Correct interpretation of offsets also depends on the base-address/index mapping used by the AMDGPU ASIC support code; the raw offset constants alone do not encode the full MMIO address.

## Risks

- Any incorrect offset or base index can redirect a register read/write to the wrong GPU register. In this chunk that could affect shader dispatch/programming, render target/depth state, cache invalidation, UTCL retry behavior, SR-IOV isolation controls, or WGS compute launch.
- The `gfxdec0` block restarts at low offsets with `_BASE_IDX 1`; code that assumes offset monotonicity or ignores `_BASE_IDX` could misaddress these registers.
- The first and last blocks are incomplete in this chunk. A merged report must avoid treating the visible `padec` tail or `comp_wgsdec` prefix as full block coverage.
- Generated array-like runs are easy to damage with manual edits. Missing one slot in viewport/scissor, shader user data, color target, TCP watch, or CU-reserve sequences can cause subtle feature-specific failures.
- This is generated hardware metadata. Manual fixes should generally be made in the source register description/generator and regenerated, rather than patched ad hoc in the header.

## Unresolved Cross-Chunk References

- The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` block begins before line 7417; preceding GE/PA macros and the block's full context are outside this chunk.
- The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` block continues after line 9897. The `_BASE_IDX` for `regWGS_COMPUTE_PGM_LO` and later WGS compute program, VMID, resource-limit, destination/static thread management, scratch, restart, and dispatch status registers must be resolved from the next chunk.
- File-level include guards, license/provenance comments, and any full-file generation metadata are outside this range.
- Bitfield shift/mask definitions and semantic meanings for individual register bits are not present in this offset header chunk and must be resolved from companion generated headers or hardware documentation.
