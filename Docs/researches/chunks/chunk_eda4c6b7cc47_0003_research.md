# Chunk Research: chunk_eda4c6b7cc47_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 15196-21033

## Scope

This chunk is a generated-style AMD SOC21 GPU register enumeration header segment. It contains no functions, executable statements, or runtime algorithms. Its API surface is the set of C `typedef enum` names, enumerator constants, and `#define` constants that other AMDGPU register programming code can include and use as symbolic encodings for hardware register fields, packet/event selectors, performance counter mux selectors, cache policies, shader/texture modes, command processor selectors, and graphics pipeline modes.

The chunk starts inside the existing `SPI_PERFCNT_SEL` enum and ends inside the `PH_PERFCNT_SEL` enum, so both boundaries depend on adjacent chunks for complete enum definitions.

## Public API Surface

The visible APIs are compile-time constants. Major groups in this line range are:

- Tail of `SPI_PERFCNT_SEL`, covering SPI shader/export performance selectors for resource allocator accumulators, export arbitration, pixel shader allocation/starvation, export stalls, shader/vgpr write paths, export throttling, and SPI busy state.
- SPI register-field enums: `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PS_LDS_GROUP_SIZE`, `SPI_SAMPLE_CNTL`, `SPI_SHADER_EX_FORMAT`, and `SPI_SHADER_FORMAT`.
- SQ enums and values: shader memory address/alignment modes, SQ/SQG performance selectors, cache/resource descriptor selectors, texture sampler modes, thread-trace masks, wave/watch/debug states, SQ indirect register partitions, SQ register-address ranges, shader exception bit numbers, inserted instruction IDs, wait-counter partitions, dependency-counter sizes, and SQ EDC FUE control bits.
- COMP constants: `CSCNTL_TYPE`, `CSDATA_TYPE`, and width defines for control/data type, address, and payload fields.
- GE/VGT/WD/GB constants: geometry engine performance selectors, vertex grouper/tessellator draw/event/index/primitive/topology/source/stage modes, WD IA draw encodings, GS thread ID size, GB EDC DED mode, and tiling table sizes.
- GLX/GL1/TA/TEX/TCP/TD/GL2 constants: cache hierarchy and texture path performance selectors, sampler address/filter/border/format enums, TA-TC request/address modes, TCP cache/watch/opcode/DSM policies, TD texture data performance selectors, and GL2A/GL2C performance selectors.
- GRBM and CP constants: global/per-shader-engine GRBM performance selectors, pipe compatibility, CPC/CPF/CPG latency statistics and performance selectors, CP perf window selectors, scratch atomic op selector, ME/pipe/ring IDs, perfmon states, SEM/IQ/VMID/SRCID and register-space range defines.
- SX, DB, PA/SU, and PH constants: shader export/blend/downconvert optimization modes, depth-buffer compare/flush/watermark/PRT/Z/stencil/pixel-pipe enums, large DB performance selector table, PA `SU_PERFCNT_SEL`, and beginning of PH `PH_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes declarations only:

- `typedef enum NAME { ... } NAME;` creates integer constants and a typedef for hardware field values.
- `#define NAME literal` creates preprocessor constants for bit positions, field sizes, register ranges, and special values.

Any control-flow impact is indirect: callers elsewhere may branch on, program registers with, or validate against these symbolic values. This chunk does not itself enforce validity, ordering, range bounds, or hardware availability.

## State and Data Model

The state represented here is hardware configuration and telemetry namespace, not software-owned mutable state.

- Most enum values are small integer encodings intended to be written into register bitfields or packet fields.
- Performance selector enums, including `SQ_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `GL2C_PERF_SEL`, `GRBM*_PERF_SEL`, `CPC/CPF/CPG_PERFCOUNT_SEL`, `SX_PERFCOUNTER_VALS`, `PerfCounter_Vals`, `SU_PERFCNT_SEL`, and `PH_PERFCNT_SEL`, map human-readable hardware event names to perf-counter mux IDs.
- Several enums deliberately include reserved or dummy values, such as `*_RSVD_*`, `*_RESERVED_*`, `DUMMY_LAST`, `DUMMY_END`, and sparse numeric gaps. Consumers must preserve explicit numeric assignments rather than infer dense ranges.
- Bit-mask and shift pairs appear for SQ thread-trace token/register/wave-type masks. The `*_BIT` constants define mask values, while the `*_SHIFT` constants define bit indices.
- Register-space and field-partition defines encode address ranges or bitfield start/size values, for example `SQIND_*`, `SQ_GFXDEC_*`, `SIMM16_WAITCNT_*`, `CONFIG_SPACE*`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, and `CONTEXT_SPACE_*`.

## Dependencies

This header segment depends only on the C compiler/preprocessor and on the surrounding header structure. It does not include other files or refer to types from other headers in the visible lines.

Downstream dependencies are expected in AMDGPU register programming, command submission, debugging, and performance-monitoring code that includes `soc21_enum.h` and uses these constants with SOC21 register definitions. The constants must align with separate register offset/field headers and hardware packet definitions; this chunk does not show those consumers.

Cross-block semantic dependencies are visible by naming:

- SPI/SQ/TA/TCP/TD/GL1/GL2/GRBM/CP/SX/DB/PA/PH perf selector values are likely consumed by perf counter setup paths.
- VGT and CP event/state constants overlap in purpose with command processor event packets and draw/dispatch programming.
- Texture and sampler enums in SQ and TEX groups represent similar concepts with different naming conventions, so consumers must select the namespace expected by the relevant register field.
- Cache-policy and request-mode enums under SQ/TEX/TA/TCP/GL1/GL2 are tightly coupled to memory hierarchy register fields outside this chunk.

## Risks and Edge Cases

- The chunk begins mid-enum at `SPI_PERF_RA_ACCUM2_SIMD_FULL_GS = 0x000000ca`; earlier `SPI_PERFCNT_SEL` members and the enum declaration are outside this chunk. A merged report must reconstruct that enum from the previous chunk.
- The chunk ends mid-enum at `PH_PERF_SEL_SC5_PA3_FIFO_FULL = 0x00000297`; the remainder and closing typedef of `PH_PERFCNT_SEL` are outside this chunk. Any parser or summarizer that treats this chunk alone as standalone C will see an incomplete enum.
- Numeric gaps are common and likely intentional hardware encodings. Examples include sparse performance selectors and skipped reserved values. Code must not convert these to implicit sequential enums.
- Several identifiers are generic or globally named, such as `UNDEF`, `STALL`, `OVERRUN`, `POINTLIST`, `LINESTRIP`, and `TRISTRIP`. Because they are plain C enum constants, they enter the global namespace and can collide if incompatible headers are combined.
- Some enum families duplicate concepts with different prefixes, for example SQ texture clamp/filter/depth compare names versus TEX clamp/filter/depth compare names. Accidentally mixing them may compile because all are integer constants, but may program the wrong field namespace.
- Very large perf selector enums are easy to truncate or mismerge. `SQ_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `GL2C_PERF_SEL`, `PerfCounter_Vals`, `SU_PERFCNT_SEL`, and `PH_PERFCNT_SEL` should be handled as explicit lookup tables.
- Reserved/dummy values should be preserved for ABI and hardware documentation fidelity, even when they appear unused.

## Unresolved Cross-Chunk References

- Start boundary: `SPI_PERFCNT_SEL` is opened before line 15196. Earlier members, its comment header, and its `typedef enum` line are in the preceding chunk.
- End boundary: `PH_PERFCNT_SEL` continues after line 21033. Later SC5, additional shader engine/pipe entries, and the closing `} PH_PERFCNT_SEL;` are in the following chunk.
- Hardware register consumers are not visible in this chunk. References from register offset headers, packet builders, perf counter setup code, shader debug/thread-trace code, and texture/cache programming code must be researched elsewhere.
- The meaning of client indices, shader-engine indices, cache-channel indices, and pipe/PA/SC numbering is only implicit in names here; topology-specific interpretation requires adjacent SOC21 register documentation or consumer code.
