# Chunk Research: chunk_45ceca367456_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 1-2931

## Scope

This chunk is the opening portion of the generated AMD GC 11.0.0 register-default header. It starts with the AMD/MIT-style license and opens the include guard `_gc_11_0_0_DEFAULT_HEADER` at lines 23-24. Within the requested range it defines 2,793 `reg*_DEFAULT` preprocessor constants plus the include guard macro. The file is declarative: every hardware default is represented as a C preprocessor `#define` mapping a generated register-default symbol to a 32-bit hexadecimal literal.

The chunk is organized by generated `// addressBlock:` comments. Address blocks covered in whole or in part:

| Lines | Address block | Register-default macros |
| --- | --- | ---: |
| 27-453 | `gc_sdma0_sdma0dec` | 424 |
| 454-880 | `gc_sdma0_sdma1dec` | 424 |
| 881-925 | `gc_grbmdec` | 42 |
| 926-987 | `gc_cpdec` | 59 |
| 988-1018 | `gc_padec` | 28 |
| 1019-1053 | `gc_sqdec` | 32 |
| 1054-1109 | `gc_shsdec` | 53 |
| 1110-1121 | `gc_tpdec` | 9 |
| 1122-1136 | `gc_gdsdec` | 12 |
| 1137-1183 | `gc_rbdec` | 44 |
| 1184-1204 | `gc_gceadec2` | 18 |
| 1205-1209 | `gc_spipdec2` | 2 |
| 1210-1215 | `gc_gceadec3` | 3 |
| 1216-1222 | `gc_pmmdec` | 4 |
| 1223-1228 | `gc_utcl1dec` | 3 |
| 1229-1252 | `gc_gcvmsharedpfdec` | 21 |
| 1253-1303 | `gc_gcvml2pfdec` | 48 |
| 1304-1314 | `gc_gcvmsharedvcdec` | 8 |
| 1315-1537 | `gc_gcvml2vcdec` | 220 |
| 1538-1595 | `gc_gceadec` | 55 |
| 1596-1820 | `gc_shdec` | 222 |
| 1821-2056 | `gc_cppdec` | 233 |
| 2057-2076 | `gc_spipdec` | 17 |
| 2077-2148 | `gc_cpphqddec` | 69 |
| 2149-2163 | `gc_tcpdec` | 12 |
| 2164-2252 | `gc_gdspdec` | 86 |
| 2253-2774 | `gc_gfxdec0` | 519 |
| 2775-2781 | `gc_pfvf_cpdec` | 4 |
| 2782-2786 | `gc_pfvf_grbmdec` | 2 |
| 2787-2819 | `gc_pfvf_padec` | 30 |
| 2820-2841 | `gc_pfvfdec_rlc` | 19 |
| 2842-2854 | `gc_pfvf_sqdec` | 10 |
| 2855-2859 | `gc_pfonly_cpdec` | 2 |
| 2860-2865 | `gc_pfonly_cpphqddec` | 3 |
| 2866-2897 | `gc_rmi_rmidec` | 29 |
| 2898-2914 | `gc_pfonly_didtdec` | 14 |
| 2915-2924 | `gc_pfonly_spidec` | 7 |
| 2925-2931 | `gc_pfonly_utcl1dec` | 6 |

## APIs

The exported API is a flat macro namespace consumed by other AMDGPU register tables and initialization code:

- Include guard: `_gc_11_0_0_DEFAULT_HEADER`.
- Register default macros: `reg<REGISTER_NAME>_DEFAULT`, each expanding to a hexadecimal integer literal. Examples include `regSDMA0_CNTL_DEFAULT`, `regGRBM_CNTL_DEFAULT`, `regCP_RB_WPTR_POLL_CNTL_DEFAULT`, `regGCVM_CONTEXT0_CNTL_DEFAULT`, `regSPI_SHADER_PGM_RSRC4_PS_DEFAULT`, `regCP_HQD_PQ_CONTROL_DEFAULT`, `regPA_SC_RASTER_CONFIG_DEFAULT`, and `regSPI_FEATURE_CTRL_DEFAULT`.
- The macro names mirror hardware register names rather than defining typed C objects. There are no functions, structs, enums, inline helpers, or arrays in this chunk.

Major macro families visible in this range:

- SDMA defaults for two engines, `SDMA0` and `SDMA1`, each with common engine registers plus eight queue register groups (`QUEUE0` through `QUEUE7`). The two blocks are structurally parallel and share many values such as `CNTL` `0x00002440`, `CHICKEN_BITS` `0x0107d186`, queue `RB_CNTL` `0x00040800`, queue `IB_CNTL` `0x00000100`, and queue `RB_AQL_CNTL` `0x00004000`.
- GRBM/CP/CPF/CPC/CPG defaults for graphics register bus management and command processor status, thresholds, ring buffers, queue descriptors, doorbells, preemption, suspension, HPD, and debug/watch registers.
- Graphics pipeline defaults for PA/VGT/WD/IA/GE/SQ/SPI/TA/TD/GDS/RB/CB/DB register groups.
- GCEA and GCVM defaults for memory arbitration, VM apertures, L2 control, invalidation engines, page-table base/start/end ranges, and protection fault registers.
- Shader and compute defaults in `gc_shdec`, including per-stage SPI shader program/user-data defaults, compute dispatch/user-data defaults, static thread-management masks, and resource/control defaults.
- PF/VF and PF-only virtualization-sensitive defaults near the end of the chunk, including CP, GRBM, PA, RLC, SQ, CP HQD, RMI, DIDT, SPI, and part of UTCL1/GCRD.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control flow is the include guard opened at lines 23-24. The corresponding closing `#endif` is outside this line range, so this chunk alone is not a complete standalone header.

Consumers select values by naming the generated macros directly or through other generated register metadata. Any behavioral sequencing, register writes, masking, or conditional programming occurs in downstream driver code, not in this header.

## State And Data Semantics

The chunk encodes reset or default hardware state for GC 11.0.0 registers. Most defaults are zero, indicating disabled, unprogrammed, empty, idle, or clear state depending on the register. Nonzero defaults identify expected hardware reset configuration and are often repeated across related register groups.

Notable nonzero state patterns visible here:

- SDMA engine defaults configure base engine behavior, UTCL1 behavior, queue control, context status, AQL control, and diagnostic/status values. The SDMA queue defaults repeat for queues 0-7 in both engines.
- GRBM defaults include clocking/idle controls, trap masks, interrupt-credit/power controls, and UTCL2 invalidation range start/end values.
- CP defaults include command-processor free counts, header dump sentinels (`0xdef0def0`), ring/queue thresholds, queue availability/statistics defaults, suspend/DDID/HPD/HQD controls, interrupt routine high defaults, and busy hysteresis values.
- PA/VGT/GE defaults set DMA FIFO depths, primitive/shader array configuration, geometry rate controls, and safe interface register values.
- SQ/SPI defaults include shader queue configuration, interrupt mask defaults, wave lifetime limits, GDS credits, export/scoreboard buffer sizes, and wave-control pipe percentages.
- VM defaults include GCVM L2 control/protection/invalidation values, 16 context-control defaults, 18 invalidation engine request defaults, and repeated context page-table/address fragment defaults.
- GDS defaults include per-VMID size defaults and per-VMID GWS defaults.
- `gc_gfxdec0` covers a broad graphics context state surface: depth/stencil DB registers, scissor/viewport registers, PA/CB color target registers, CP context identity, VGT state, blend/color/depth controls, and rasterization/binning controls.
- PF/VF and PF-only blocks encode virtualization and privileged defaults, including RLC scheduler defaults, RMI routing/scoreboard/clock defaults, DIDT EDC throttle/stall patterns, and SPI feature controls.

## Dependencies

This header has no C includes and depends only on the C preprocessor. Its practical dependencies are generated naming contracts shared with sibling GC 11.0.0 register headers:

- Address/register offset headers are expected to define matching `reg*` register identifiers for the same hardware blocks.
- Shift/mask headers are expected to define bitfield semantics for decoding or composing these default literal values.
- AMDGPU initialization and golden-register programming paths may compare these `_DEFAULT` values with hardware-reset state or use them as baseline values when programming registers.

Because this file only provides literal defaults, it does not validate register existence, bitfield compatibility, ASIC stepping, virtualization mode, or firmware interactions by itself.

## Risks

- The chunk is generated and very large; manual edits risk silent hardware misconfiguration. A one-bit default change can alter queue setup, VM fault handling, shader dispatch behavior, clock/power behavior, or virtualization isolation.
- Macro namespace is global after inclusion. Name collisions are avoided only by the generated `reg..._DEFAULT` naming convention and the include guard.
- Many groups are repetitive (`SDMA0/1` queues, GCVM contexts/invalidation engines, GDS VMIDs, viewports, CB color slots). Mechanical copy/paste or generator bugs could produce plausible-looking but wrong values that are hard to spot in review.
- Several values are sentinel-like or all-bit masks, such as `0xdef0def0`, `0xffffffff`, and repeated `0x01fffe00`/`0x02f80000`. Downstream code must treat them as hardware-defined literals, not generic boolean or signed values.
- The requested range ends inside `gc_pfonly_utcl1dec`; code or reports that treat this chunk as a complete address block will miss one immediately following GCRD default and the later PF-only blocks.
- The include guard is opened but not closed in this chunk. Parsing this line range alone as a complete translation unit would fail unless the rest of the header is present.

## Unresolved Cross-Chunk References

- `gc_pfonly_utcl1dec` continues past the chunk boundary. Line 2932, outside this requested range, defines `regGCRD_CREDIT_SAFE_DEFAULT`; this should be handled by the next chunk.
- The file-level include guard closing `#endif` is outside this chunk.
- Later address blocks beginning after line 2931, including `gc_pfonly_pmmdec`, `gc_pfonly_tcpdec`, and subsequent GC 11.0.0 default groups, are not covered here but are part of the same generated header.
- Register offsets, bit masks, and any initialization code that consumes these defaults live in other files and are not visible in this chunk.
