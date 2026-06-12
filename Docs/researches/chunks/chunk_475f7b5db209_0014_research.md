# Chunk Research: chunk_475f7b5db209_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 32582-34997

## Scope

This chunk is a middle slice of the generated GC 12.1.0 shader-mask header. It contains C preprocessor constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include directives in this range.

The range begins inside the `PA_SC_ENHANCE_3` register definition: line 32581, just before the chunk, defines `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT`, while this chunk starts at `PA_SC_ENHANCE_3__ECO_SPARE2__SHIFT`. It then covers complete field/mask groups for multiple graphics address blocks, and ends inside the shift definitions for `WGS_COMPUTE_DISPATCH_INITIATOR` before that register's remaining shifts and all masks.

Visible address blocks include:

- pre-address-block PA/SC rasterizer and scan-converter controls through line 33106.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_sqdec`: SQ user/debug and shader memory-base fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_spidec`: SPI debug, arbitration, feature, resource-limit, PC config, and compute wavefront context-save status fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_utcl1dec`: UTCL1 control, FIFO, GCRD, and identity-mode fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_tcpdec`: TCP invalidate/status/control/cache/compression/hash/LDS fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_spidec`: per-CU SPI resource reserve and enable fields for CU 0 through CU 15.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_tcpdec`: TCP UTCL0 retry/thrashing, TXA, TCP credit, and congestion fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxudec`: graphics user/delegated register fields for rings, trap screens, thread trace userdata, caches, DB occlusion counters, SPI config/throttle, attribute ring, SQG events, launch guarantee, and SPI TCP control.
- The beginning of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`: early `WGS_COMPUTE_DISPATCH_INITIATOR` shift fields only.

## APIs And Data Defined

The public API surface is a large set of preprocessor macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros encode bit positions and bit masks for use with the matching GC 12.1.0 register-offset header and AMDGPU register access helpers.

Major visible register families include:

- PA/SC controls: `PA_SC_ENHANCE_3`, binner overrides, PBB override flags, DSM controls, tile steering, FIFO sizing, packer wave ID controls, ATM controls, force-EOV counts, binner event controls 0-3, binner timeout/perf controls, trap screen locks, `PA_PH_ENHANCE`, VRS/HIZ/HIS surface controls, HIZ/HIS debug fields, and `SC_MEM_SCOPE`.
- SQ and shader memory fields: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, shader TBA/TMA address halves, indirect index/data user fields, and user command fields.
- SPI debug and scheduling fields: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, `SPI_RESET_DEBUG`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `PC_CONFIG_CNTL_0`, `PC_CONFIG_CNTL_1`, and `SPI_COMPUTE_WF_CTX_SAVE_STATUS`.
- UTCL1 and memory translation controls: `UTCL1_CTRL_0`, `UTCL1_CTRL_2`, `UTCL1_FIFO_SIZING`, GCRD target disable/safe-credit fields, and `UTCL1_IDENTITY_MODE0` through `UTCL1_IDENTITY_MODE7`.
- TCP/TXA cache and memory-path fields: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `TCP_CNTL3`, `TCP_CREDIT`, `TCP_COMPRESSION_CNTL`, `TCP_ARB`, `TCP_UTCL0_CNTL1`, `TCP_UTCL0_CNTL2`, `TCP_UTCL0_STATUS`, RQID/hash controls, multiple `TCP_SET_HASH_MASK_*` registers, `LDS_CONFIG`, UTCL0 thrashing/retry timers, `TXA_CNTL`, `TXA_CNTL_AUX`, `TXA_STATUS`, `TXA_TDM_ARB_CNTL`, `TXA_TDM_CNTL`, `TCP_CREDIT2`, and `VC_CONGESTION_CONTROL`.
- Per-CU SPI reserve fields: `SPI_RESOURCE_RESERVE_CU_0` through `SPI_RESOURCE_RESERVE_CU_15` define per-CU resource reservation limits for VMID groups, GDS, LDS, and VGPRs; `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` define corresponding enable bits.
- GFXU-visible fields: VGT ring size/parameter fields, GE position/primitive ring base and size fields, PA line stipple and screen extent fields, P3D/HP3D/general trap screen controls, `SQ_THREAD_TRACE_USERDATA_0` through `_7`, `SQC_CACHES`, TA CS base address fields, DB occlusion counter low/high fields, SPI config controls, GS throttle controls, attribute ring base/size fields, SQG event enables, compute WGS enable, group launch guarantee controls, GOG allocation controls, and SPI TCP LDS partition controls.
- WGS dispatch fields at the tail: only the shift macros from `COMPUTE_SHADER_EN` through `SCALAR_L1_INV_VOL` are visible in this chunk.

Bitfield widths are encoded by masks rather than explicit constants. Single-bit flags use masks such as `0x00000001L`; multi-bit fields use contiguous masks such as `PA_SC_BINNER_CNTL_OVERRIDE__OVERRIDE_MASK 0xF0000000L`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS__CTX_SAVE_STATE_WAVEID_MASK 0xFFFF0000L`, and `SPI_CONFIG_CNTL_1__PS_GROUP_TIMEOUT_MASK 0xFF800000L`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is preprocessor declaration order, grouped by register comments and generated address-block comments.

The normal consuming flow is indirect:

1. AMDGPU or generated register-table code includes `gc_12_1_0_sh_mask.h` with the matching offset/header files for GC 12.1.0.
2. Code selects a symbolic register and field, then uses the `__SHIFT` and `_MASK` macros to pack, update, extract, or compare register values.
3. Register access helpers combine the field constants with MMIO reads/writes or packet/register programming paths elsewhere in the driver.

Because this file is data-only, any behavioral effect is caused by downstream code using these masks to program hardware fields. Incorrect values here can redirect or corrupt bitfield updates without creating local C control-flow changes.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. It defines compile-time constants that describe mutable GPU hardware state owned by consumers.

State represented by the visible fields includes:

- rasterization, scan conversion, binner, primitive packing, VRS, HIZ/HIS, trap-screen, and perf/debug state in PA/SC/PH blocks.
- shader/SQ debug state, shader memory base/configuration, and indirect user command/index/data selection.
- SPI wave scheduling, debug trapping, resource limiting, context-save status, per-CU reserve policy, launch guarantee policy, throttle state, attribute ring programming, and WGS-related dispatch state.
- UTCL1/TCP/TXA cache, translation, invalidation, retry, hash, compression, LDS partitioning, credit, and congestion controls.
- graphics ring base/size state, line stipple/screen extents, thread-trace userdata, SQC cache controls, TA base address state, and DB occlusion counter fields.

Several registers represent read-oriented status or counter state, such as `SQ_DEBUG_STS_GLOBAL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, `TCP_STATUS`, `TCP_UTCL0_STATUS`, `TXA_STATUS`, and DB occlusion count registers. Others represent write-oriented controls or tunables, such as invalidate bits, FIFO sizes, arbitration controls, retry thresholds, hash masks, reserve enables, and launch guarantee thresholds.

## Dependencies

- This header depends on exact generated GC 12.1.0 register naming. Token-pasting consumers require the register and field macro names to match companion offset headers and generated register lists.
- The companion offset header for the same ASIC family supplies the register addresses; this chunk only supplies field shifts and masks.
- Downstream AMDGPU code commonly uses these constants with helper macros that combine `(value << FIELD__SHIFT) & FIELD_MASK` or with register-update helpers that take mask/shift pairs.
- The address-block comments imply hardware IP dependencies on PA/SC, SQ, SPI, UTCL1, TCP, TXA, VGT, GE, DB, SQC, TA, and WGS units. The chunk does not define the units themselves or their MMIO base addresses.
- The constants are generated hardware contract data, so correctness depends on the external ASIC register database or generator that produced this file.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can silently program the wrong field while leaving compilation successful.
- Shift and mask pairs must remain aligned. For example, a field with `__SHIFT 0x10` must have a mask whose low set bit is bit 16; generated consumers may assume the pair is consistent.
- Single-bit and multi-bit fields share naming conventions. Consumers should not infer a boolean solely from the field name; the mask width is authoritative.
- Some field names include `RESERVED`, `RSVD`, or `ECO_SPARE`. These should be preserved as generated because reserved/spare fields may still be part of the hardware ABI or used by bring-up/debug code.
- This requested range is not a syntactically complete semantic unit. It starts after the first `PA_SC_ENHANCE_3` shift and ends before the rest of `WGS_COMPUTE_DISPATCH_INITIATOR`; chunk-local validation must account for those intentional boundary splits.
- Repeated per-instance and per-CU blocks are easy to corrupt by copy/paste. `SPI_RESOURCE_RESERVE_CU_0` through `_15` and `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` should stay structurally identical except for the CU index in the macro name.
- Wide full-register masks such as `*_BASE_MASK 0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned-style use by consumers. Treating these values as signed arithmetic values would be risky outside the established macro patterns.
- Registers with status/counter semantics should not be assumed writable merely because masks exist in this header; access direction is defined by hardware documentation and consumer code outside this chunk.

## Unresolved Cross-Chunk References

- `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT` and the `//PA_SC_ENHANCE_3` header are immediately before this chunk. The rest of the `PA_SC_ENHANCE_3` masks are visible here, but the register group is not wholly contained by the requested line range.
- `WGS_COMPUTE_DISPATCH_INITIATOR` continues after line 34997 with additional shift fields, including vector L1 invalidation, ping-pong/tunnel/restore, wave32, AMP shader, preemption, interleave, dispatch, trace queue ID, and the full set of masks. This chunk only sees the opening shifts.
- Absolute register addresses and base indices are unresolved here; they are in the matching GC 12.1.0 offset/base headers and generated SoC base tables.
- The runtime paths that read or write these fields are outside the chunk, including AMDGPU graphics setup, debug, context-save, shader memory, cache/TLB, TCP/TXA, and compute dispatch code.
- The source generator and authoritative hardware register database are not visible, so the reason for reserved gaps, spare fields, and block-specific field widths cannot be proven from this chunk alone.
