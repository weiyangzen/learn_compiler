# Chunk Research: chunk_051bebda9bf7_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`  
Line range: 5021-7502

## Scope And Purpose

This chunk is part of a generated AMD GC 11.5.0 register offset header. It exposes preprocessor constants for MMIO/register-table offsets and companion base-index constants. The chunk contains 2,406 `#define reg...` lines: 1,203 register offset macros and 1,203 matching `_BASE_IDX` macros. It has no functions, structs, enums, inline helpers, or runtime code.

The source range begins at the tail of the preceding `gc_pfvf_grbmdec` block with `regGRBM_NOWHERE` and then defines full or partial address blocks for PA/SC, SQ, CP, DIDT, SPI, TCP, GDS, UTCL1, PMM, GC CAC, GFXU, RS64 command processor, GL/cache, and performance-counter register spaces.

## API Surface

The public API in this chunk is entirely C preprocessor macro names. Consumers include this header and pass the symbolic offsets to AMDGPU register-access helpers, usually together with the paired `_BASE_IDX` value when the register-access layer needs an address-space/base selection.

Important macro groups visible in this chunk:

- `regPA_SC_*` and `regPA_PH_*` in `gc_pfvf_padec`, covering variable rate shading surface controls, rasterizer/scanner enhancements, binning controls, trap-screen locks, light-shaft event configuration, and related PA/SC FIFO or packer controls.
- `regSQ_*` and `regSH_MEM_*` in `gc_pfvf_sqdec`, covering runtime SQ configuration, debug status, shader trap base/address registers, and shader memory configuration.
- PF-only CP, HPD/ROQ, DIDT, SPI, TCP, GDS, UTCL1, PMM, and GC CAC registers, including `regCP_DEBUG_2`, `regCP_HPD_*`, `regDIDT_*`, `regSPI_*`, `regTCP_*`, `regGDS_*`, `regUTCL1_*`, `regGCR_*`, and `regGC_CAC_*`.
- `regSPI_RESOURCE_RESERVE_CU_*` and `regSPI_RESOURCE_RESERVE_EN_CU_*` in `gc_pfonly2_spidec`, defining per-CU SPI resource reservation and enable offsets.
- `gc_gfxudec` offsets for CP EOP/fence registers, pipeline statistics, scratch registers, CP atomic/preop registers, DMA and semaphore registers, PA trap-screen registers, SQ thread-trace userdata, SQC cache control, TA base addresses, DB occlusion counters, GDS direct/atomic/streamout registers, and SPI config/attribute-ring registers.
- `gc_cprs64dec` offsets for MES and RS64 command processor state, including MES control/status, RISC-like machine CSRs, doorbell controls, local aperture and scratch mappings, CP/RS64 interrupt and queue state, HQD/PQ/MQD-style queue registers, and large repeated `regCP_GFX_RS64_DC_APERTURE*` register families.
- `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec` cache/interconnect controls, status, invalidate, and throttle registers.
- `gc_perfddec` performance counter offsets for CPG/CPC/CPF, GRBM, GE, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, and the start of TCP performance counter registers.

Every non-`_BASE_IDX` register macro in this chunk has a matching `_BASE_IDX` macro with value `1`. The only visible exception to the chunk-level start pattern is that `regGRBM_NOWHERE` at lines 5021-5022 belongs to an address block opened before this chunk.

## Address Blocks

The visible address-block boundaries are:

| Lines | Address block | Base address | Register macro count | First register | Last register in chunk |
| --- | --- | --- | ---: | --- | --- |
| 5021-5022 | preceding `gc_pfvf_grbmdec` tail | previous chunk | 1 | `regGRBM_NOWHERE` | `regGRBM_NOWHERE` |
| 5025-5094 | `gc_pfvf_padec` | `0x2a500` | 34 | `regPA_SC_VRS_SURFACE_CNTL` | `regPA_SC_BINNER_OUTPUT_TIMEOUT_COUNTER` |
| 5097-5118 | `gc_pfvf_sqdec` | `0x2a780` | 10 | `regSQ_RUNTIME_CONFIG` | `regSQ_SHADER_TMA_HI` |
| 5121-5126 | `gc_pfonly_cpdec` | `0x2e000` | 2 | `regCP_DEBUG_2` | `regCP_FETCHER_SOURCE` |
| 5129-5136 | `gc_pfonly_cpphqddec` | `0x2e080` | 3 | `regCP_HPD_MES_ROQ_OFFSETS` | `regCP_HPD_STATUS0` |
| 5139-5168 | `gc_pfonly_didtdec` | `0x2e400` | 14 | `regDIDT_INDEX_AUTO_INCR_EN` | `regDIDT_IND_DATA` |
| 5171-5190 | `gc_pfonly_spidec` | `0x2e500` | 9 | `regSPI_GDBG_WAVE_CNTL` | `regSPI_COMPUTE_WF_CTX_SAVE_STATUS` |
| 5193-5202 | `gc_pfonly_tcpdec` | `0x2e680` | 4 | `regTCP_INVALIDATE` | `regTCP_CNTL2` |
| 5205-5210 | `gc_pfonly_gdsdec` | `0x2e6c0` | 2 | `regGDS_ENHANCE2` | `regGDS_OA_CGPG_RESTORE` |
| 5213-5228 | `gc_pfonly_utcl1dec` | `0x2e600` | 7 | `regUTCL1_CTRL_0` | `regGCRD_CREDIT_SAFE` |
| 5231-5240 | `gc_pfonly_pmmdec` | `0x2e640` | 4 | `regGCR_GENERAL_CNTL` | `regGCR_SPARE` |
| 5243-5540 | `gc_pfonly_gccacdec` | `0x2eb40` | 148 | `regGC_CAC_CTRL_1` | `regSE_CAC_IND_DATA` |
| 5543-5608 | `gc_pfonly2_spidec` | `0x2f000` | 32 | `regSPI_RESOURCE_RESERVE_CU_0` | `regSPI_RESOURCE_RESERVE_EN_CU_15` |
| 5611-6204 | `gc_gfxudec` | `0x30000` | 296 | `regCP_EOP_DONE_ADDR_LO` | `regSPI_ATTRIBUTE_RING_SIZE` |
| 6207-7082 | `gc_cprs64dec` | `0x32000` | 437 | `regCP_MES_PRGRM_CNTR_START` | `regCP_GFX_RS64_INTERRUPT1` |
| 7085-7110 | `gc_gl1dec` | `0x33400` | 12 | `regGL1_ARB_CTRL` | `regGL1C_CTRL2` |
| 7113-7130 | `gc_chdec` | `0x33600` | 8 | `regCH_ARB_CTRL` | `regCHC_STATUS` |
| 7133-7192 | `gc_gl2dec` | `0x33800` | 29 | `regGL2C_CTRL` | `regGL2A_RESP_THROTTLE_CTRL` |
| 7195-7204 | `gc_gl1hdec` | `0x33900` | 4 | `regGL1H_ARB_CTRL` | `regGL1H_ARB_STATUS` |
| 7207-7502 | `gc_perfddec` | `0x34000` | 147 in this chunk | `regCPG_PERFCOUNTER1_LO` | `regTCP_PERFCOUNTER1_HI` |

## Control Flow

There is no executable control flow in this chunk. The effective compile-time flow is inclusion of this guarded header, followed by macro substitution wherever driver code references one of these `reg...` constants. Ordering still matters for human review and generated-registry consistency: address-block comments group related offsets, and the `_BASE_IDX` macro immediately follows each offset macro.

The chunk has several intentional alias patterns where different symbolic names share the same numeric offset, preserving naming compatibility for different hardware/firmware views. Examples visible here include `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` both at `0x1821`, `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` both at `0x2048`, and MES interrupt-vector aliases such as `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO` and their high-half equivalents.

## State Model

The chunk does not allocate or mutate software state. It describes hardware state addresses. State represented by these constants includes:

- PF/VF-visible graphics controls for PA/SC and SQ runtime/debug setup.
- PF-only controls for power/current throttling (`DIDT`), cache and memory-management credit controls, SPI resource limits, and GC CAC telemetry/control.
- Command processor and graphics pipeline counters, fences, EOP completion addresses, scratch registers, semaphore/wait registers, DMA registers, and GDS atomics in `gc_gfxudec`.
- MES/RS64 processor state and queue/context state in `gc_cprs64dec`, including control/status, interrupt, doorbell, local memory apertures, debug state, queue descriptors, and RS64 data-cache aperture maps.
- Cache/interconnect state for GL1/GL2/CH blocks.
- Performance counter low/high register pairs and filter/control-adjacent counters in `gc_perfddec`.

Because these are raw offsets, correctness depends on the numeric values matching the GC 11.5.0 hardware specification and the rest of the generated AMD register database.

## Dependencies And Consumers

This header depends only on the C preprocessor and its own include guard from the file-level header. It includes no other headers in this chunk and defines no types.

Likely consumers are AMDGPU GC 11.5.0 driver code and generated register accessor macros that include this offset header together with corresponding shift/mask headers, such as `gc_11_5_0_sh_mask.h`, and ASIC-specific register access helpers. Those consumers expect:

- The symbolic macro names to remain stable.
- The numeric offsets to be relative to the documented address block layout.
- The `_BASE_IDX` companion macro to be present for every `reg...` macro used with indexed register access.
- Aliased register names to remain available when older code, firmware interfaces, or debug tooling uses an alternate symbolic name for the same offset.

## Risks

- Numeric-offset drift is the central risk. A single wrong constant can redirect reads or writes to unrelated GPU hardware state.
- Alias macros are easy to misinterpret as accidental duplicates. Removing or deduplicating them could break existing call sites or firmware/debug naming expectations.
- The chunk starts and ends mid-file and partially crosses address-block boundaries. `regGRBM_NOWHERE` belongs to a block opened before line 5021, and `gc_perfddec` continues after line 7502 with additional TCP/GL2/performance-counter definitions.
- PF-only and PF/VF blocks are mixed in one generated header. Using a PF-only offset in a VF or virtualization path may be invalid even though the macro is globally visible.
- All visible `_BASE_IDX` values are `1`; consumers that assume a different base index for these blocks would access the wrong register aperture.
- Many registers are low/high pairs. Consumers must preserve correct 64-bit read/write ordering and pairing, but this header cannot enforce that.
- Performance counter register ordering is not uniform across all blocks: for example SPI and PC counters in this range list high before low for several pairs, while many other families use low before high. Code must use symbols rather than infer pair order from sequence.

## Unresolved Cross-Chunk References

- The `gc_pfvf_grbmdec` address-block declaration and base address are in the previous chunk; this chunk only contains its final `regGRBM_NOWHERE` macros.
- The full file-level include guard, copyright, earliest address blocks, and any file-generation provenance are outside this chunk.
- `gc_perfddec` continues after line 7502. This chunk ends at `regTCP_PERFCOUNTER1_HI`; later TCP performance counters, filters, GL2 counters, or other performance blocks must be covered by the next chunk.
- Field definitions, bit masks, and reset/default semantics are not in this offset header chunk. They must be reconciled with companion generated shift/mask headers and hardware documentation.
- Runtime call sites that read or write these macros are outside this chunk, so access permissions, sequencing requirements, register-locking rules, and ASIC-specific conditionals remain unresolved.
