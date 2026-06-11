## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`

This chunk is a generated-style AMD GPU hardware enum header. It defines numeric constants used to program or decode SOC24 GPU register fields, especially performance-counter selector values and fixed encodings for graphics pipeline blocks.

Purpose:
- Provides C `typedef enum` definitions and `#define` constants mapping human-readable AMD hardware signal names to exact numeric encodings.
- Visible blocks cover parts of PH, SC, TC, SPI, SQ, GL1, GRBMH, TA/TCP/TD, GL2, SX, DB, and SU-related configuration/performance selections.
- The chunk starts mid-`PH_PERFCNT_SEL` and ends mid-`SU_PERFCNT_SEL`, so this is only a partial view of the header.

Important symbols/configuration:
- `PH_PERFCNT_SEL`: visible tail defines repeated per-SC/per-PA performance signals such as FIFO reads/writes, empty/full status, EOP/event/FPOV/FPOP/dealloc events, then aggregate status selectors.
- `PhSPIstatusMode`: selects PH/SPI status reporting mode.
- SC raster/binning enums: `BinEventCntl`, `BinMapMode`, `BinSizeExtend`, `BinningMode`, `PkrMap`, `RbMap`, `ScMap`, `SeMap`, selector enums like `ScXsel`, `ScYsel`, `SeXsel`, `SeYsel`.
- `SC_PERFCNT_SEL`: large selector enum for scan converter counters, including window validity, stalls/starves, tile/supertile histograms, PBB/binning events, VRS/VRC events, DB interface events, PWS sync, and PKR/PC traffic.
- `TC_OP`, `TC_OP_MASKS`, `TC_NACKS`, `TC_EA_CID`: encodings for texture/cache operation types, atomic variants, cache flush/invalidate operations, NACK/fault types, and client IDs.
- SPI enums: shader/fog/sample/export format controls plus `PC_PERFCNT_SEL` and `SPI_PERFCNT_SEL` for primitive assembler/PC and shader processor interface counters.
- SQ enums and constants: instruction/resource/texture encodings, wave/debug modes, performance selectors, SQ register partition offsets/sizes, decoder address ranges, exception bit positions, wait-counter bit partitions, and hardware-inserted instruction IDs.
- GL/TA/TCP/TD/GL2/SX/DB/SU performance enums: selectors for cache hierarchy, texture addressing/data, memory/cache operations, color/depth export, depth/stencil operations, and primitive setup/clipping counters.

Dependencies:
- This chunk has no visible includes or function dependencies.
- Consumers depend on the enum names and exact integer values matching SOC24 hardware documentation/register encodings.
- The symbols are plain C enum constants/macros, so users likely include this header in driver code that writes register fields, decodes perf counters, or exposes debug/perf tooling.

Integration role:
- Acts as an ABI-like contract between AMDGPU driver source and GPU hardware register layouts.
- Performance tooling and driver register programming can use symbolic names instead of raw selector values.
- The many `*_PERF_SEL_*` enums likely feed hardware performance counter mux selection registers; the non-perf enums encode modes for rasterization, shader export, texture sampling, cache policy, wave control, and depth/stencil behavior.

Risks:
- Numeric values are critical. Reordering, renumbering, or filling reserved gaps would silently program the wrong hardware signal.
- Some enums contain reserved or dummy entries (`*_RESERVED_*`, `*_DUMMY_LAST`, `SQ_PERF_SEL_NONE2`) that should not be assumed usable just because they compile.
- Several enums intentionally have gaps in values; code must not assume dense ranges unless the specific enum block proves it.
- The chunk contains repeated short names like `UNDEF`, `RAW`, `PS`, and `FORCE_OFF` in global enum scope. Because C enum constants share the ordinary identifier namespace, collisions with other included headers are a potential maintenance issue.
- Typo-like names appear to be hardware-spec names and should not be “fixed” casually, e.g. `TC_OP_MASK_FLUSH_DENROM`.

Study notes:
- Treat this file as hardware data, not behavioral logic.
- Best way to read it is by block prefix: `SC_` for scan converter, `SQ_` for shader queue/core, `SPI_` for shader processor interface, `TA/TD/TCP` for texture path, `GL1/GL2` for caches, `DB` for depth buffer, `SX` for shader export, `SU` for setup.
- For compiler or ABI research, the most relevant visible sections are `SQ_INST_TYPE`, `SQ_PERF_SEL`, `TC_OP`, `SQ_*_PARTITIONS`, wait-counter partitions, and resource/texture format enums because they encode instruction/resource semantics and low-level binary/register conventions.
