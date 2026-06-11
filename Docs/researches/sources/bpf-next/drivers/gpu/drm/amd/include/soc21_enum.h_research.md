# Research: sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h/chunk-3f2259807f2b-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h/chunk-3f2259807f2b-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h/chunk-3f2259807f2b-00003-of-00004_research.md` |
| 4 | 786432-861878 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h/chunk-3f2259807f2b-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3f2259807f2b-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h`

**Purpose:**  
This is a generated-style AMD SOC21 hardware enum header. It defines numeric constants for register field values used by AMDGPU display, memory, SDMA, DisplayPort/HDMI, AUX/I2C, clocking, power, CRC, perfmon, and cursor/control blocks. The values are ABI/hardware-facing: they map symbolic names to exact bitfield encodings.

**Important symbols/configuration:**  
- Header guard: `_soc21_ENUM_HEADER`.
- Conditional OpenGL blend aliases under `!_DRIVER_BUILD` and `!GL_ZERO`, mapping `GL__*` names to `BLEND_*`.
- Broad enum groups visible in this chunk include:
  - chip/cache/perf enums: `MTYPE`, `PERFMON_COUNTER_MODE`, `SDMA_PERFMON_SEL`, `SDMA_PERF_SEL`
  - display pipeline: `CNVC_*`, `DSCL_*`, `CM_*`, `DPP_TOP`, `HUBP`, `HUBPREQ`, `HUBPRET`, `MPC_*`, `MPCC_*`, `FMT_*`, `OPP_*`, `OTG_*`
  - link/output: `DCCG_*`, `HPD_*`, `DP_*`, `DIG_*`, `DP_AUX_*`, `DOUT_I2C_*`, `DIO_*`, `AFMT_*`
- Many enums are simple boolean encodings where `0` means disable/false/no-op and `1` means enable/true/action, but this is not universal.

**Dependencies:**  
The file has no includes in the visible chunk. Its only visible dependency is optional use of externally defined `BLEND_*` symbols for the `GL__*` aliases when not building with `_DRIVER_BUILD`.

**Integration role:**  
This header is intended to be consumed by low-level AMDGPU/DC register programming code. The enum values are likely paired with register field macros from companion SOC21 headers. Because the constants encode hardware register values directly, users should treat them as part of the hardware programming contract rather than normal internal enums.

**Risks:**  
- Numeric values must not be renumbered or “cleaned up”; gaps and reserved values are meaningful.
- Several names are generic or collision-prone, e.g. `ENABLE`, `BYPASS`, `SIGNED`, `UNSIGNED`, `OKAY`, `RESERVED_*`, so including this header broadly can pollute the C namespace.
- Some visible spellings look hardware/source-generated and should not be casually corrected, e.g. `DIGTIAL`, `PAHSE`, `MOME`, `RESETET`, `PROGRASSIVE`, `RAED`.
- Duplicate semantic concepts appear in many blocks with different prefixes and sometimes inverted meanings, so code should use the enum matching the exact register field.

**Study notes:**  
This chunk is mostly declarative data, not executable logic. Read it as a hardware dictionary: enum name identifies the register field/domain, enumerators identify legal encoded values. For compiler or tooling study, it is useful as an example of large C headers with many typedef enum declarations, sparse numeric assignments, repeated reserved names, and global enumerator namespace pressure. The chunk ends at the start of `DP_STREAM_MAPPER Enums`, so later definitions and the closing guard are not visible here.

### Chunk 2: `chunk-3f2259807f2b-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h`

**Purpose:** This chunk is a large AMD SoC21 hardware enum header. It maps register-field encodings to named C constants for display, audio, PHY, compression, writeback, graphics pipeline, cache, RLC, and shader processor blocks. The values are hardware-facing ABI/configuration constants, not algorithmic code.

**Important symbols/configuration:** Major visible enum groups include `HDMI_STREAM_ENC_*`, `HDMI_TB_ENC_*`, `DP_STREAM_ENC_*`, `ENUM_DP_SYM32_ENC_*`, `ENUM_DP_DPHY_SYM32_*`, `APG_*`, `DCIO_*`, `DCIOCHIP_*`, `PWRSEQ_*`, many `AZ*` HD-audio controller/endpoint enums, `DSCC*`, `DWB*`, `RDPCSPIPE_*`, `GDS_PERFCOUNT_SELECT`, `BlendOp`, `CBPerfSel`, `SC_PERFCNT_SEL`, `TC_OP`, `GL2_OP`, `RLC_*`, and `SPI_PERFCNT_SEL`. Most enums are dense field values starting at `0x0`, but some are sparse or semantic masks, such as `DSCC_ICH_RESET_ENUM` using `0x1/0x2/0x4/0x8` and `TC_OP_MASKS` / `GL2_OP_MASKS` using bit masks.

**Dependencies:** No includes or external symbols are visible in this chunk. The only language construct used is C `typedef enum`. Because these names live in the global C namespace, generic names like `ENABLE_ENUM`, `POWER_STATE_ENUM`, `MEM_PWR_FORCE_CTRL`, and `CLOCK_GATING_DISABLE_ENUM` are collision-sensitive.

**Integration role:** Driver code likely includes this header alongside register offset/mask headers to write readable symbolic values into AMD GPU MMIO/register fields. The visible groups cover display stream setup, HDMI/DP packet generation, audio codec control, panel power sequencing, DSC/DWB display features, RDPCS/PHY link configuration, graphics color buffer/rasterizer perf counters, texture/cache operations, and RLC/SPI performance/debug selection.

**Risks:** Numeric values must not be reordered or “cleaned up”; they encode hardware ABI. Several names appear generated from specs and contain typos or odd spellings, for example `PAHSE`, `STEAM`, `DENROM`, `PROCESING`, and mixed-case entries like `RDPCSPIPE_TEST_CLK_SEL_REF_DIG_FR_clk`; consumers may depend on these exact identifiers. Reserved values are explicitly modeled and should be preserved. Some enums represent status bits, masks, or reset commands rather than ordinary choices, so treating every enum as a simple sequential option can produce invalid register programming.

**Study notes:** Read these constants as register-field dictionaries. Pay attention to block prefixes to understand scope: `DP/HDMI/DCIO/AZ/DSC/DWB/RDPCS` are display/audio/link related, while `GDS/CB/SC/TC/GL2/RLC/SPI` are graphics/cache/control related. For compiler or parser work, this file is useful stress input: very long enum lists, repeated generated naming patterns, explicit hex initializers, reserved aliases, sparse values, and large enum bodies such as `CBPerfSel` and `SC_PERFCNT_SEL`.

### Chunk 3: `chunk-3f2259807f2b-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h`

Partial header chunk containing SOC21 AMD GPU hardware enumeration constants and register-field values. It is data-only C source: `typedef enum` blocks and `#define` constants, with no functions, includes, structs, or runtime logic visible.

Important symbols/configuration:
- Ends the visible tail of `SPI_PERFCNT_SEL`, then defines SPI shader/export related enums such as `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PS_LDS_GROUP_SIZE`, `SPI_SAMPLE_CNTL`, `SPI_SHADER_EX_FORMAT`, and `SPI_SHADER_FORMAT`.
- Large SQ/SQC/SP section defines shader core memory modes, instruction types, texture/sampler fields, thread-trace token masks, wave scheduling/type enums, perf counter selectors, indirect register partitions, exception bit positions, wait-counter partitions, and inserted instruction IDs.
- GE/VGT section defines geometry engine perf selectors, draw/index/primitive/source modes, events like `CACHE_FLUSH`, `CS_PARTIAL_FLUSH`, `THREAD_TRACE_START`, `DRAW_DONE`, tessellation modes, and IA draw metadata enums.
- GLX/GL1/TA/TCP/TD/GL2C sections enumerate cache, texture address, sampler, ray tracing BVH, GL1/GL2, TCP, TA, and TD perf events and mode fields.
- GRBM/CP sections define graphics register bus manager perf events, per-SE variants, pipe compatibility levels, CP latency/perf selectors, queue/window selectors, scratch atomic ops, ME/pipe/ring IDs, perfmon states, VMID/SRCID widths, and MMIO address-space ranges.
- SX/DB/PA/PH sections define export/blend/downconvert settings and large raster/depth/stencil/primitive/perf selector tables. The chunk ends mid-`PH_PERFCNT_SEL`.

Dependencies and integration role:
- These constants are hardware-facing ABI values for SOC21 register programming, packet construction, performance counter selection, tracing, cache control, and graphics pipeline setup.
- The values are intended to be consumed by other DRM/AMDGPU code that writes register fields or decodes hardware state. No local dependency logic is visible in this chunk.
- C enum constants are unscoped, so names like `UNDEF`, `POINTLIST`, `LINESTRIP`, `FORCE_OFF`, `STALL`, and `SIZE_8K` enter the global preprocessor/C namespace when included.

Risks:
- Numeric values are the contract. Renumbering, filling gaps, sorting, or changing “reserved” entries would break hardware programming.
- Several tables intentionally contain sparse ranges and reserved holes, e.g. perf selector gaps and `GL2A_PERF_SEL_RTN_CREDIT_STALL_CLIENT10` to `CLIENT11` skipping `0x66`.
- The chunk starts and ends inside declarations, so correctness cannot be judged from this partial view alone.
- Generic enum type names such as `PerfCounter_Vals` and generic enumerators increase collision risk in a large kernel include graph.

Study notes:
- Treat this file as generated or register-spec-derived source, not hand-designed API code.
- Group by block comments: `SQ`, `GE`, `GLX`, `TA`, `TCP`, `TD`, `GL2C`, `GRBM`, `CP`, `SX`, `DB`, `PA`, `PH`.
- For compiler/repository study, this is useful as a stress case for parsing huge enum lists, hexadecimal constants, sparse enum values, unscoped C enumerators, and macro constants that encode bit positions, widths, address ranges, and hardware table sizes.

### Chunk 4: `chunk-3f2259807f2b-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc21_enum.h`

This chunk is the tail of an AMDGPU SoC21 hardware enum header. It contains compile-time numeric identifiers for hardware performance-counter selectors, interrupt handling modes/selectors, DMA events, ROM signature data, and video surface pixel formats. These constants are ABI/binary-tooling-relevant because their integer values are register-programming payloads, not arbitrary software enum values.

Important symbols visible here:

- `PH_PERFCNT_SEL`: final portion of a large primitive/hardware frontend performance selector enum. This chunk covers `PH_PERF_SEL_SC5_*`, `SC6_*`, `SC7_*`, aggregate `PH_PERF_SEL_[1-8]_SC_ARB_*`, and `PH_PERF_SC[0-7]_FIFO_STATUS_[0-3]`. Values run through `0x3ff`.
- `PhSPIstatusMode`: small mode enum for PH/SPI status reporting: largest PA/PH FIFO count, selected PA/PH FIFO count, or disabled.
- `RMIPerfSel`: RMI perf selectors for RB RMI write/read requests across all CIDs.
- `GCRPerfSel`: PMM/GCR request classification counters, covering SDMA0/1, CPC/CPG/CPF, virtual/physical/all requests, UTCL2 events, RLC, PM, and PIO request groups. Values are densely assigned from `0x00` to `0x8d`.
- `UTCL1PerfSel`: UTCL1 translation/cache performance events such as requests, hits, misses, UTCL2 requests/returns, stalls, faults, invalidations, and bypass requests.
- `IH_CLIENT_TYPE`, `IH_INTERFACE_TYPE`, `IH_RING_ID`, `IH_VF_RB_SELECT`: compact interrupt-handler configuration enums.
- `IH_PERF_SEL`: large interrupt-handler performance selector enum for cycle/idle state, ring-buffer full/overflow/wrap/writeback events, BIF line edges, client interrupts, per-VF ring-buffer events for VF0-VF15, drain-drop events, and load-rptr events.
- `SEM_PERF_SEL`: semaphore/performance selectors for request signals and waits across SDMA/UVD/VCE/ACP/ISP/VP8/CP engines, offload/poll wait lanes, MC/ATC request/return/XNACK/invalidation events.
- `LSDMA_PERF_SEL`: local SDMA performance selectors for ring/IB/exec/MC/SEM/interrupt/cache/MMHUB/UTCL1 events. The numbering has visible gaps, so consumers must not assume all values are contiguous.
- `ROM_SIGNATURE`: fixed `0x0000aa55` ROM signature constant.
- `EFC_SURFACE_PIXEL_FORMAT`: UVD EFC pixel format IDs for RGB/YCrCb/planar/packed/mono formats and bit-depth/layout variants.

Dependencies are purely C preprocessor/type-system level in this chunk: it defines enums and one macro, with no functions, includes, or runtime logic visible. Integration is via AMDGPU SoC21 register programming code that can include this header and pass these symbolic values to hardware registers, diagnostic tooling, debugfs/perf plumbing, firmware-facing paths, or generated register/ASIC tables.

Risks and cautions:

- Numeric stability is critical. Renumbering, inserting unvalued enum members, or “normalizing” gaps would change hardware-facing values.
- Several enums encode repeated patterned ranges, especially SC/PA lanes and VF0-VF15 ring-buffer events. Copy/paste mistakes are plausible and should be checked against the hardware spec or generated source, not inferred from naming alone.
- The file is partially visible here. The opening of `PH_PERFCNT_SEL`, include guards, comments, and any earlier enums are outside this chunk, so no conclusions should be drawn about the complete header structure beyond the closing `#endif`.
- Plain C enums usually have implementation-defined underlying size, but all visible values fit comfortably in signed 32-bit `int`. The important contract is the explicit integer value used in register fields.
- `LSDMA_PERF_SEL` has holes such as missing `0x16`, `0x17`, `0x24`, `0x2c`, `0x2d`, `0x2f`, and `0x30`; table-driven tools should preserve explicit values.

Study notes: treat this as a hardware vocabulary file. The useful way to read it is by block prefix: `PH_*` for primitive/hardware frontend counters, `GCR_*` and `UTCL1_*` for memory translation/request paths, `IH_*` for interrupt handler and SR-IOV ring-buffer observability, `SEM_*` for semaphore/wait arbitration, `LSDMA_*` for DMA engine state, and `EFC_*` for video pixel formats.
