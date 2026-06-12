# Chunk Research: chunk_ae944ab4ca5b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 2409-4824

## Scope

This chunk is a generated-style C preprocessor register bitfield header segment for AMD GC 9.1 ASIC registers. It contains only `#define` constants for field shifts and masks, plus comment markers naming register groups and address blocks. There are no functions, types, storage objects, includes, or conditional compilation blocks in this range.

The line range begins inside the `SQC_EDC_CNT2` register definition and ends after `GB_GPU_ID`. The immediately preceding chunk owns the start of `SQC_EDC_CNT2`; the immediately following chunk continues the RB/GB section with `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ`.

## APIs and Data Surface

The public surface exported by this chunk is macro-only. Each hardware register field generally has two constants:

- `REGISTER__FIELD__SHIFT`: bit offset of the field within a 32-bit register value.
- `REGISTER__FIELD_MASK`: bit mask for the same field, using `L`-suffixed hexadecimal constants.

Consumers combine these macros with the corresponding register address macros from sibling generated headers, usually by masking, shifting, and composing MMIO register values. This chunk does not itself define access helpers such as `REG_SET_FIELD`, nor does it define register addresses.

Major API groups visible in the chunk:

- `SQC_EDC_CNT2` tail and complete `SQC_EDC_CNT3`: SQC error count fields for instruction/data banks, including SEC/DED and FIFO SED counters.
- `SQ_*` instruction and shader queue encoding fields: `SQ_IND_INDEX`, `SQ_CMD`, time registers, instruction formats (`SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VOP*`, `SQ_VINTRP`) and operand modifier encodings.
- `SQ_LB_*`, `SQ_EDC_*`, and `SQ_THREAD_TRACE_WORD_*`: load-balancer counters, shader EDC counters/control, and thread-trace packet word layouts.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, `SQ_M0_GPR_IDX_WORD`: buffer/image/sampler/scratch descriptor field layouts.
- `SQC_ICACHE_UTCL1_*` and `SQC_DCACHE_UTCL1_*`: instruction/data cache UTCL1 control and status bitfields.
- `gc_shsdec` address block marker with `SX_DEBUG_1` and many `SPI_*` shader processor interpolator/wavefront lifetime/debug/counter/trap-screen definitions.
- `gc_tpdec` address block marker with `TD_*` texture data and `TA_*` texture address/control/status/protection-style fields.
- `gc_gdsdec` address block marker with `GDS_*` configuration, protection fault, EDC, DSM, and watchdog/CSB fields.
- `gc_rbdec` address block marker with `DB_*`, `CC_RB_*`, and `GB_*` render backend/depth buffer/global backend configuration fields.

## Control Flow

There is no executable control flow. Include-time behavior is linear macro definition. The only ordering dependency is textual: later code in the same translation unit can use macros once this header has been included.

Comment markers provide logical grouping but do not affect preprocessing. The `addressBlock:` comments at lines 3672, 4023, 4192, and 4412 indicate register decode regions (`gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`) and help map the macro names to hardware blocks.

## State Model

The chunk defines symbolic views over hardware register state, not software state. The relevant mutable state is external MMIO/register contents owned by the GPU. These macros describe how callers should read or write subfields within 32-bit register values.

Important state categories:

- Shader/SQ state: wave, SIMD, thread, VMID, command, instruction encoding, descriptor, scratch, timestamp, EDC, and thread trace fields.
- SQC cache state: UTCL1 cache control bits, invalidate controls, stall behavior, status, and retry/error-related flags.
- SPI/SX state: wavefront lifetime limits/status, CU masks, GDS credits, export/scoreboard buffer sizing, active-wave counters, load-balancer counters, and trap-screen address/range values.
- TD/TA texture pipeline state: request/control toggles, DSM configuration, cache/status bits, address/data-path control, address translation behavior, and scratch/status registers.
- GDS state: aperture/base/size, VMID protection faults, read/write/atomic operation fault metadata, EDC counter sources, OA counter fields, DSM watchdog settings, and CSB fields.
- RB/DB/CC/GB state: depth buffer debug toggles, credit/watermark/fifo/cache-policy fields, DFSM flush and limit settings, RB redundancy/backend disable fields, address configuration, backend map, and GPU id.

## Dependencies

Direct dependencies inside this chunk are limited to the C preprocessor and standard integer constant syntax. There are no local symbols imported from other files in this range.

Semantic dependencies are external:

- Register address definitions must come from companion generated headers for GC 9.1.
- Access macros/functions in AMDGPU DRM code are expected to apply these masks and shifts when reading or writing registers.
- Hardware documentation or generated register database is the source of truth for field meanings and legal values; this header only exposes field positions.
- Adjacent chunks are needed for complete boundary registers: `SQC_EDC_CNT2` starts before line 2409, while `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ` start after line 4824.

## Risks and Gotchas

- The chunk starts mid-register. Lines 2409-2433 contain only the latter part of `SQC_EDC_CNT2`; a per-register analysis must merge with lines 2403-2408 from the previous chunk.
- The chunk ends at `GB_GPU_ID`; continuing RB/GB definitions begin at line 4825. Any report for the whole file should avoid treating `GB_GPU_ID` as the end of the logical `gc_rbdec` block.
- Macro names encode the hardware contract. Renaming or changing values is ABI-like for driver code and can silently corrupt MMIO programming.
- Masks and shifts must stay paired. A wrong shift with a correct mask, or vice versa, can produce plausible-looking but incorrect field writes.
- Several fields cover all 32 bits, for example `*_DATA_MASK`, `*_TIME_MASK`, `GB_BACKEND_MAP__BACKEND_MAP_MASK`, and watchdog/timestamp values. Callers must not assume every field is narrow.
- Some fields represent counters or status bits, while others are controls. The header does not encode read-only, write-only, write-one-to-clear, reset, or side-effect semantics.
- Many similarly named families differ by small field-width changes, such as `SQ_FLAT_0__OFFSET_MASK` versus `SQ_GLBL_0__OFFSET_MASK`, and SQC instruction versus data cache controls. Copying field handling between families is error-prone.
- The `L` suffix assumes these constants are used in contexts where `long` width and signedness do not alter the intended 32-bit mask operations. Existing kernel idioms usually handle this, but custom tooling should normalize values carefully.

## Unresolved Cross-Chunk References

- `SQC_EDC_CNT2`: comment and first shift definitions are outside this chunk at lines 2403-2408; this chunk contains the remaining shifts and all masks.
- Earlier `SQC_EDC_*` definitions, including `SQC_EDC_FUE_CNTL`, are visible just before the range and provide context for the SQC error reporting cluster.
- `gc_rbdec` continues after this chunk with `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ`; those are not covered here.
- File-level include guards, generation metadata, and register address pairings are outside this line range.
