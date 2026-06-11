# Research: sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h/chunk-a1c754337fae-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h/chunk-a1c754337fae-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h/chunk-a1c754337fae-00003-of-00004_research.md` |
| 4 | 786432-816784 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h/chunk-a1c754337fae-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a1c754337fae-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h` (chunk 1/4)

This chunk is a large C header that defines numeric enums for AMD `soc24` GPU and display hardware programming. It is effectively a register-field/value catalog: code elsewhere can use symbolic names instead of raw bitfield literals when programming command processor, caches, SDMA, display pipes, timing generators, DP/HDMI blocks, AUX/I2C engines, and audio packet hardware.

- **Purpose**
  - Centralizes exact hardware-facing constants as `typedef enum` definitions with fixed hex values.
  - Covers many IP blocks in one place: CP perfmon, GL/UTCL cache behavior, SDMA performance selectors, pixel/surface formats, cursor/scaler/color-management blocks, HUBP/HUBBUB, MPC/MPCC, OTG/OPTC timing, DCCG clocks, DP/DIG/TMDS/HDMI, DOUT I2C, AFMT audio, and AUX/HPD.
  - The top preprocessor block also provides OpenGL-style alias macros like `GL__ZERO` -> `BLEND_ZERO` when not building the driver.

- **Important symbols and configuration**
  - Include guard: `_soc24_ENUM_HEADER`.
  - Compatibility macros depend on `_DRIVER_BUILD` and `GL_ZERO`; they assume `BLEND_*` names exist in the including environment.
  - Hardware opcode/value enums with ABI significance:
    - `GL2_OP` and `GL2_OP_MASKS`: exact L2 request/atomic op encodings, including 32/64-bit, return/no-return, invalidate/writeback, compression-key reads.
    - `SURFACE_PIXEL_FORMAT`: exhaustive format IDs for RGB/YUV/mono/float/unorm/snorm layouts; likely critical for scanout and hubp/dpp programming.
    - `SDMA_PERFMON_SEL` and `SDMA_PERF_SEL`: performance counter mux selections for DMA internals, cache/VM traffic, queue selection, and metadata paths.
    - `PERFMON_*`, `CP_PERFMON_*`, `SPM_PERFMON_STATE`: perf counter control/state encodings.
    - Display-pipeline enums are grouped by block comments, which is the main structure for navigation: `CM`, `DPP_TOP`, `DC_PERFMON`, `HUBP`, `HUBPREQ`, `HUBPRET`, `CURSOR`, `MPC_CFG`, `MPCC`, `FMT`, `OPP`, `OTG`, `DCCG`, `DP`, `DIG`, `DOUT_I2C`, `AFMT`, etc.
  - Many enums include explicit reserved values (`RESERVED_*`, `*_RSV`), which signals bit-pattern compatibility requirements.

- **Dependencies**
  - No functions or structs in this chunk; it is a pure declaration header.
  - Depends only on the C preprocessor and on external symbol names for the `GL__*` aliases.
  - Likely consumed by register-definition headers, low-level driver code, firmware interface code, and diagnostic/perf tooling that must match hardware encodings exactly.

- **Integration role**
  - Acts as a shared ABI layer between human-readable driver code and hardware register/packet encodings.
  - The breadth of blocks suggests it supports both graphics/memory subsystems and DCN display pipeline programming in a single SoC generation namespace.
  - Because values are explicit, downstream code can safely serialize them into registers, command streams, or firmware messages without recomputing encodings.

- **Risks**
  - C enum constants live in the global identifier namespace, and this file uses many generic names such as `ENABLE`, `SIGNED`, `BYPASS`, `RAMA`, `RESERVED_1`; that creates high collision risk when included broadly.
  - Misusing near-duplicate enum families is easy: e.g. `SDMA_PERFMON_SEL` vs `SDMA_PERF_SEL`, `CUR_MODE` vs `CURSOR_MODE`, multiple `*_LUT_*` families, or different blocks reusing similar semantic names.
  - Reserved encodings are present throughout; using them accidentally could program undefined hardware behavior.
  - The header appears machine-generated; editing by hand is risky because numeric drift would silently break register programming.
  - This chunk is partial and ends mid-enum (`DP_STREAM_ENC_READ_CLOCK_CONTROL`), so consumers may rely on additional definitions not visible here.

- **Study notes**
  - Read it as a hardware dictionary, not business logic.
  - Navigate by block banners/comments; they map closely to hardware IP blocks.
  - When tracing a driver path, first identify the relevant IP block, then search this file for that block’s enum family to decode register values.
  - For review work, pay special attention to enums with explicit opcodes/formats (`GL2_OP`, `SURFACE_PIXEL_FORMAT`, timing/CRC selectors, DP/HDMI packet controls), since those are the most ABI-sensitive.

### Chunk 2: `chunk-a1c754337fae-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`

Partial view of a large AMD SoC24 GPU register-enum header. This chunk contains only constant definitions: `typedef enum` blocks and a few `#define` register-field constants. There are no functions, structs, includes, or executable logic visible here.

Purpose: provide symbolic names for hardware register field values used by AMDGPU/DC display, audio, command processor, graphics frontend, cache, memory, and performance-counter programming. The values are fixed numeric ABI-like encodings for MMIO/register packets, so correctness depends on exact names and integer assignments.

Important visible groups:

- DisplayPort/display pipeline:
  - `DP_STREAM_ENC_*`, `ENUM_DP_SYM32_ENC_*`, `ENUM_DP_DPHY_SYM32_*`
  - Cover stream reset/active state, audio mute, CRC validity, component depth, pixel encoding, GSP payload/trigger behavior, lane count, link training/test-pattern modes, scheduler status, stream override, and PHY output mode.
- Audio/display I/O:
  - `APG_*`, `DCIO_*`, `DCIOCHIP_*`, `PWRSEQ_*`
  - Cover audio CRC/debug modes, DTO rates/divisors, GPIO/I2C/AUX tuning, UNIPHY muxing, HPD masks, genlock/swaplock masks, backlight PWM, and panel power sequencing.
- Azalia/HDA audio:
  - `AZ*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`
  - Cover CORB/RIRB sizes, controller reset/status bits, stream synchronization, codec converter format fields, channel counts, sample rates, mute controls, pin/widget capabilities, unsolicited responses, and output stream run/reset/error/interrupt fields.
- DSC/DWB display blocks:
  - `DSCC_*`, `DSCCIF_*`, `DWB_*`, `DWBCP_*`
  - Cover DSC enable/version/line-buffer/component-depth fields, display writeback CRC/overflow/memory power, gamut remap, OGAM LUT configuration, and frame capture modes.
- RDPCS/RDPCSTX PHY/transport:
  - `RDPCSTX_*`, `RDPCS_*`, `RPDCSTX_*`
  - Cover clock gating/enables, SRAM/TX resets, FIFO status and masks, DP-alt toggles, PHY mux/ref/rate/width/power-state values, lane packing/bit-ordering, and test clock selection.
- Graphics/command processor/perf:
  - `RLC_*`, `GE*`, `VGT_*`, `CH*`, `GRBM_*`, `CP*`, `GCRPerfSel`, `GC_EA_CPWD_*`, `GCVML2_*`, `GCUTCL2_*`
  - Cover RLC doorbell/perf/SPM commands; geometry engine perf counters; VGT primitive, event, tessellation, draw-source/type, and index modes; cache hierarchy perf selectors; GRBM busy-source selectors; CP latency/perf window selectors and scratch atomic ops; GCR request classes; VM/L2 generic event selectors.
- Color buffer/pixel backend:
  - `BlendOp`, `BlendOpt`, `CBMode`, `CBPerf*`, `CombFunc`, `MemArbMode`
  - Cover blend factors/combiner behavior, CB modes, clear/op filters, and a large set of CB performance events including cache, export, blend, format, and event counters.
- Primitive hub:
  - `PH_PERFCNT_SEL`
  - Very large perf-selector enum for shader/primitive hub arbitration, FIFO, event, EOP, deallocation, and per-SC/per-PA activity signals. The chunk cuts off inside this enum.

Notable `#define` constants visible:

- COMP field widths: `CSDATA_TYPE_WIDTH`, `CSDATA_ADDR_WIDTH`, `CSDATA_DATA_WIDTH`, `CSCNTL_TYPE_WIDTH`, `CSCNTL_ADDR_WIDTH`, `CSCNTL_DATA_WIDTH`.
- Graphics thread id width: `GSTHREADID_SIZE`.
- CP queue/interrupt/config address constants: `IQ_QUEUE_SLEEP`, `IQ_OFFLOAD_RETRY`, `IQ_SCH_WAVE_MSG`, `IQ_DEQUEUE_RETRY`, `IQ_INTR_TYPE_*`, `VMID_SZ`, `CONFIG_SPACE_*`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, `CONTEXT_SPACE_*`.

Dependencies and integration role: this header is a shared hardware-definition dependency. Other AMDGPU kernel code can include it to write readable register programming code instead of raw literals. The constants likely pair with generated register offset/mask/shift headers, but those companion files are not visible in this chunk.

Risks:

- Numeric values are hardware contract values; changing even a name-value mapping can break register programming or command packet encoding.
- Many enum names are generic or duplicated in meaning, e.g. multiple `ENABLE_ENUM`, `POWER_STATE_ENUM`, `MEM_PWR_*`, and repeated Azalia format enums. Include-order/name-collision risk is real because these are plain C enum tags/constants in the global namespace.
- Several values are explicitly reserved; callers must not treat dense enum ranges as all valid modes.
- Some identifiers contain apparent typos preserved from hardware docs, such as `STEAM_STOPPED`, `CAPABLILITY`, `PROCESING`, and mixed-case `RDPCS_TEST_CLK_SEL_REF_DIG_FR_clk`; avoid “cleaning” them without checking all users.
- This chunk begins and ends mid-file, so header guards, includes, preceding enums, and trailing enum completion are not visible.

Study notes: read this as generated hardware ABI data, not hand-authored application logic. The useful learning path is to map each enum family to a GPU block, then find call sites that program corresponding registers. For compiler or binary-tooling work, the key point is that these constants define stable symbolic encodings used when producing or decoding GPU command/register state.

### Chunk 3: `chunk-a1c754337fae-00003-of-00004`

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

### Chunk 4: `chunk-a1c754337fae-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`

Partial view of an AMD GPU SOC24 enum header containing hardware-facing numeric constants. This chunk is mostly performance-counter selector enums plus a ROM signature constant and EFC pixel format enum. It ends the file with `#endif /*_soc24_ENUM_HEADER*/`.

Important symbols visible:

- `SU_PERFCNT_SEL`: tail end only, with `PERF_*` selectors around primitive output, PASX vectors, SU/CLPR sends, PA busy, and SE4/SE5 primitive filter/output/stall counters.
- `RMIPerfSel`: RMI performance selector IDs from `RMI_PERF_SEL_NONE` through RMI/RB/TC traffic, request/return validity, FIFO state, stalls, credits, TCIW, reorder FIFO, early write acknowledgements, and probe generator signals.
- `UTCL1PerfSel`: UTCL1/TLB performance selector IDs for requests, hits, misses, UTCL2 traffic/returns/faults, invalidations, bypass/filter behavior, page-size buckets, cache-core stalls/evictions, and ALOG events.
- `GC_EA_SE_PERFCOUNT_SEL`: GC EA SE performance selectors for DRAM/GMI/IO request sizing, latency start/end events, SARB activity, MAM/ARAM/DBIT events, flushes, coherent sizes, and turn-around counters.
- `LSDMA_PERF_SEL`: LSDMA performance selectors for cycles, idle/full/empty ring-buffer states, command/IB activity, MC read/write traffic, semaphore/interrupt responses, CE/F32/MMHUB/ATCL2/UTCL1 events, command operation lifecycle, ECC, and NACK generation.
- `ROM_SIGNATURE`: fixed value `0x0000aa55`, likely a ROM magic/signature constant.
- `EFC_SURFACE_PIXEL_FORMAT`: numeric pixel format IDs for RGB/RGBA/ARGB, YCrCb/CbCr variants, planar 4:2:0, packed 4:2:2, fixed/float packed RGB, and monochrome formats.

Dependencies and integration role: this header fragment defines ABI-like hardware register programming values. Consumers likely write these constants into SOC24 GPU registers or tables for perf counter selection, display/encoding surface formats, ROM parsing, or diagnostics. The exact consumers are not visible in the prompt, so usage should be verified by searching symbol references before modifying values.

Risks:

- Numeric values are hardware contracts; renumbering, removing, or reusing values can silently break register programming or tooling.
- Several enums have gaps, for example `LSDMA_PERF_SEL` skips some values; gaps should be preserved.
- The chunk starts mid-enum, so the complete `SU_PERFCNT_SEL` definition and header context are unavailable here.
- Long generated-style enum names are easy to mistype; downstream code may depend on exact spellings.
- Pixel format values are sparse and grouped by layout/bit depth; adding formats requires matching hardware documentation, not just appending sequentially.

Study notes: treat this file as a generated or hardware-spec-derived constant map rather than ordinary application logic. Useful review questions are whether enum names match the relevant SOC24 register docs, whether gaps are intentional, and whether userspace/kernel tooling has parallel copies that must stay synchronized.
