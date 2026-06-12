# Chunk Research: chunk_b2d3592fb50f_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 2511-4984

## Scope

This chunk is a generated-style C preprocessor register-offset table for AMD GC 9.0 GPU blocks. It contains only `#define` constants and address-block comments; there are no functions, structs, enums, runtime branches, or executable control flow in this line range.

The visible API surface is 1,217 register offset macros plus 1,217 matching `<macro>_BASE_IDX` macros. Each register macro follows the pattern `mmNAME value`, and each paired base-index macro records the register address space index. In this chunk the base index is `0` for the CP/SPI/HQD/DIDT/CAC/TCP/GDS/RAS blocks and `1` for the context/user config style blocks beginning with `gc_gfxdec0` and `gc_gfxudec`.

## Address Blocks And Macro Families

The chunk starts in the middle of a preceding CP address block, then declares these visible address blocks:

| Lines | Address block | Base address | Visible register span | Count | Main families |
| --- | --- | --- | --- | ---: | --- |
| 2511-2615 | incoming prior block, name outside chunk | inherited from prior chunk | `mmCP_ME2_PIPE1_INT_CNTL` `0x108a` to `mmCP_VMID_STATUS` `0x10bf` | 53 | CP/CPC/CC command processor interrupt, priority, context, VMID, instruction-cache, and status registers |
| 2619-2678 | `gc_cppdec2` | `0xc600` | `mmCP_RB_DOORBELL_CONTROL_SCH_0` `0x1180` to `mmCP_CPC_GFX_CNTL` `0x11ba` | 28 | CP doorbell, EDC counters, MQD, ring-buffer, UTCL1, soft-reset, CPC graphics control |
| 2679-2802 | `gc_spipdec` | `0xc700` | `mmSPI_ARB_PRIORITY` `0x11c0` to `mmSPI_ARB_CNTL_0` `0x11fd` | 60 | SPI arbitration, graphics debug, trap, compute queue reset, CU resource reserve and enable registers |
| 2803-2936 | `gc_cpphqddec` | `0xc800` | `mmCP_HQD_GFX_CONTROL` `0x123e` to `mmCP_HQD_PQ_WPTR_HI` `0x127c` | 65 | HQD/HPD/MQD queue descriptors, PQ/IB pointers, doorbells, EOP, atomic preop, context-save, AQL, error state |
| 2937-2944 | `gc_didtdec` | `0xca00` | `mmDIDT_IND_INDEX` `0x1280` to `mmDIDT_IND_DATA` `0x1281` | 2 | DIDT indirect index/data pair |
| 2945-2994 | `gc_gccacdec` | `0xca10` | `mmGC_CAC_CTRL_1` `0x1284` to `mmSE_CAC_IND_DATA` `0x129e` | 23 | GC/SE CAC, DIDT, EDC, droop, indirect index/data controls |
| 2995-3040 | `gc_tcpdec` | `0xca80` | `mmTCP_WATCH0_ADDR_H` `0x12a0` to `mmTCP_PERFCOUNTER_FILTER_EN` `0x12ba` | 21 | TCP watchpoint addresses/control, GATCL1/UTCL1 status, perf-counter filtering |
| 3041-3280 | `gc_gdspdec` | `0xcc00` | `mmGDS_VMID0_BASE` `0x1300` to `mmGDS_GS_CTXSW_CNT3` `0x137a` | 118 | GDS VMID base/size, GWS/OA per-VMID ownership, resets, context-switch counters |
| 3281-3340 | `gc_rasdec` | `0xce00` | `mmRAS_SIGNATURE_CONTROL` `0x1380` to `mmRAS_TA_SIGNATURE1` `0x13a0` | 28 | RAS signature control, masks, and per-block signature registers |
| 3341-4532 | `gc_gfxdec0` | `0x28000` | `mmDB_RENDER_CONTROL` `0x0000` to `mmCB_COLOR7_DCC_BASE_EXT` `0x038f` | 594 | DB/CB/PA/SPI/VGT/SX/TA graphics context registers |
| 4533-4984 | `gc_gfxudec`, partial | `0x30000` | `mmCP_EOP_DONE_ADDR_LO` `0x2000` to `mmPA_SC_P3D_TRAP_SCREEN_OCCURRENCE` `0x22a3` | 225 | CP user-config/status, scratch, atomics, command buffer metadata, VGT/WD/PA draw state |

## APIs And Consumers

The exported interface is the macro namespace itself. AMDGPU code can include this header and use constants such as `mmCP_HQD_PQ_BASE`, `mmSPI_GDBG_TRAP_CONFIG`, `mmGDS_VMID0_BASE`, `mmDB_RENDER_CONTROL`, or `mmCP_EOP_DONE_ADDR_LO` with register access helpers that expect an `mm` register offset and, separately, its `*_BASE_IDX`.

The chunk does not include accessor definitions. The dependency is therefore one-way: driver code, generated bitfield headers, and register access macros elsewhere depend on these names and exact numeric values. This chunk assumes the surrounding header has include guards and preceding/following address blocks.

## Control Flow

There is no runtime control flow. The only ordering semantics are declarative:

1. Registers are grouped by commented address blocks.
2. Within most blocks, offsets are monotonic but not fully contiguous; gaps are preserved where hardware has reserved or absent registers.
3. Every visible register define is immediately followed by a `_BASE_IDX` define.
4. Repeated indexed register families are expanded manually, such as `SPI_RESOURCE_RESERVE_CU_0..15`, `GDS_VMID0..15`, `PA_SC_VPORT_SCISSOR_0..15`, `PA_CL_VPORT_*_1..15`, and `CB_COLOR0..7`.

## State Model

This header does not own mutable software state. It models hardware state addresses:

- CP/HQD/MQD/PQ/IB/EOP macros identify command processor queue, ring, indirect buffer, fence, atomic, and context-save registers.
- SPI macros identify shader processor arbitration, debug/trap, compute queue reset, and CU reservation controls.
- CAC/DIDT/EDC/RAS macros identify power/current activity and reliability/diagnostic state.
- TCP/GDS macros identify cache/watchpoint and global data share state.
- `gc_gfxdec0` macros identify graphics context state for depth/color buffers, scissor/viewport, shader interpolation, streamout, tessellation, primitive assembly, and rasterization.
- `gc_gfxudec` macros identify user-config and command processor state including counters, scratch registers, command buffer base/size fields, coherency controls, draw index/dispatch addresses, and later VGT/PA/WD draw state.

## Dependencies And Invariants

Important invariants visible in this chunk:

- The pair count is balanced: 1,217 non-`_BASE_IDX` macros and 1,217 `_BASE_IDX` macros.
- `*_BASE_IDX` value `0` covers the initial CP/SPI/HQD/DIDT/CAC/TCP/GDS/RAS address ranges; `*_BASE_IDX` value `1` begins at `gc_gfxdec0` and continues through the visible `gc_gfxudec` range.
- Some offsets intentionally have multiple macro names. Visible aliases include `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD` at `0x125e`, `mmCP_HQD_HQ_SCHEDULER0`/`mmCP_HQD_HQ_STATUS0` at `0x1265`, `mmCP_HQD_HQ_CONTROL0`/`mmCP_HQD_HQ_SCHEDULER1` at `0x1266`, `mmCP_PIPEID`/`mmCP_RINGID` at `0x00d9`, and several CP/CP_ME atomic preop aliases at `0x205d..0x2062`.
- Repeated families use stable numeric strides that downstream code may assume when programming arrays of registers, even though the header itself does not express them as arrays.

## Risks

- Because this is a generated register map, a single incorrect hex offset or base index can cause writes to the wrong hardware register. There is no type checking around the macros.
- Duplicate offsets are not necessarily errors; several are semantic aliases. Validation scripts must distinguish expected aliases from accidental collisions.
- The chunk starts and ends on non-file boundaries. Merging must not treat the first visible CP registers as the start of their address block or `gc_gfxudec` as complete.
- Numeric gaps are common and should not be compacted by hand. They likely correspond to reserved hardware space or registers represented elsewhere.
- The macro namespace is global after inclusion; renaming, deleting, or reordering aliases may break existing driver call sites or generated tables even if values are unchanged.

## Unresolved Cross-Chunk References

- The address-block comment for the first visible lines is outside this chunk. The preceding chunk is needed to identify the block containing offsets `0x108a..0x10bf` and to capture earlier related CP interrupt-control registers such as `mmCP_ME1_PIPE0_INT_CNTL` through `mmCP_ME2_PIPE0_INT_CNTL`.
- The `gc_gfxudec` block continues after line 4984. Later chunks are needed to complete the user-config register range after `mmPA_SC_P3D_TRAP_SCREEN_OCCURRENCE`.
- The top-level include guard, license, generation provenance, and any file-level comments are outside this chunk.
- Bitfield meanings for these offsets are not present here; companion headers such as `gc_9_0_sh_mask.h` or driver code that writes these registers are needed to interpret individual fields.
