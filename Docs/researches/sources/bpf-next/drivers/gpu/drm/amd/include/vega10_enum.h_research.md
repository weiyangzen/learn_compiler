# Research: sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h/chunk-ecfd1eaa8511-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h/chunk-ecfd1eaa8511-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h/chunk-ecfd1eaa8511-00003-of-00004_research.md` |
| 4 | 786432-838592 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h/chunk-ecfd1eaa8511-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ecfd1eaa8511-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h`

**Purpose:** This header is an AMD Vega10 hardware enum definition file. The visible chunk maps many GPU/display/audio register field values to C `typedef enum` names, so driver code can use symbolic constants instead of raw bitfield values when programming hardware registers.

**Important symbols/configuration:** It starts with include guard `_vega10_ENUM_HEADER`. There is a conditional non-driver compatibility block mapping `GL__*` blend aliases to `BLEND_*` constants when `_DRIVER_BUILD` and `GL_ZERO` are not defined. The rest is almost entirely register-domain enum declarations, grouped by comments: GDS perf counters, chip/memory tiling, AZSTREAM, BLNDV, LBV, CRTC, FMT, HPD, LB, DIG/HDMI/TMDS/AFMT, DCP, DC_PERFMON, SCL/SCLV, DPRX_SD, AZF0STREAM, BLND, AZF0ENDPOINT, and AZF0INPUTENDPOINT.

**Dependencies:** This chunk has no includes. It depends only on C enum syntax, but the optional `GL__*` compatibility aliases depend on external `BLEND_*` definitions if that block is active. Consumers are expected to include this alongside Vega10 register headers that define register addresses, masks, and shifts.

**Integration role:** The file is ABI/binary-tooling-relevant because the numeric enum values are hardware contract values. Many enums encode exact bitfield payloads for graphics formats (`ColorFormat`, `SurfaceFormat`, `IMG_DATA_FORMAT`, `BUF_DATA_FORMAT`), tiling/swizzle modes (`ArrayMode`, `SWIZZLE_MODE_ENUM`, `PipeConfig`), display timing/control (`CRTC_*`), HDMI/TMDS/audio packet controls, scaler controls, cursor/plane controls, CRC/perf counters, and Azalia codec capability fields.

**Risks:** Values must not be renumbered or “cleaned up”; gaps, duplicate values, reserved entries, misspellings, and unusual names may mirror hardware specs. Examples visible here include duplicate `MTYPE_WC`/`MTYPE_RW = 1`, sparse enums like `DCP_GRPH_SW_MODE`, typo-like names such as `PAHSE`, `MOME`, `PROGRASSIVE`, and `ENANBLE`, and reserved constants occupying real encodings. The chunk ends mid-definition at `AZALIA_F0_CODEC_INPUT_PIN_PARAME`, so the file is incomplete in this prompt.

**Study notes:** Treat this as generated hardware vocabulary rather than business logic. When reading driver code, look for these enum names being shifted/masked into register writes. The key learning value is understanding how AMD display/GPU blocks expose register fields: format selection, memory layout, synchronization, packet generation, interrupt ack/mask bits, update locks, CRC/perf modes, and audio endpoint capabilities are all represented as fixed numeric encodings.

### Chunk 2: `chunk-ecfd1eaa8511-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h`

This chunk is a hardware-value vocabulary header for AMD Vega10 GPU/display blocks. It defines many `typedef enum` constants and a few `#define` ranges whose numeric values are intended to be written into, read from, or decoded from register bitfields. There is no executable logic visible here.

Important visible symbol groups include: Azalia/HD-audio codec pin and stream controls; `UNP_*` graphics/video unpacking and rotation formats; DisplayPort, DPHY, MST, AUX, and DSI link/control enums; color management (`COL_MAN_*`); DCIO/DCCG/DCO clock, GPIO, sync, backlight, debug, and reset controls; DOUT I2C/DDC transaction controls; FBC idle mask bits; CB color-buffer formats/blend/perf counters; TC memory/cache operations and nack classes; SPI shader/perf/export controls; and SQ texture, resource, thread-trace, perf, command, and addressing controls.

Dependencies are minimal in the visible chunk: it only uses C `typedef enum` and preprocessor `#define`. Integration is likely by register-programming code that includes this header alongside register address/mask headers, using symbolic names instead of raw constants for MMIO fields, packet encodings, debug/perf counter selectors, and binary trace/tooling decode paths.

Key ABI/binary-tooling concern: the integer values are the interface. Many enums encode reserved states, field selectors, hardware commands, cache ops, performance event IDs, and trace token IDs. Renaming symbols is less risky than changing values, but even spelling-looking mistakes such as `RESETET`, `DISBALE`, `MASIK`, `QUATER`, `ATTAMPS`, `STEAM`, and duplicated/reserved labels should be preserved unless regenerated from the authoritative hardware source.

Risks: C enum constants share a global namespace, so broad inclusion can collide if other headers define the same constant names. Some enums contain generic names like `ENABLE`, `ENABLE_CLOCK`, `RoundMode`, `BlendOp`, and `SurfaceNumber`. Values must also fit the target register field width; several large selector enums, especially `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL`, extend well beyond small bitfields and are probably only valid for specific selector registers.

Study notes: read this as a register schema fragment, not as type-safe application logic. When tracing compiler or driver behavior, map writes of these constants to the owning hardware block and register field. For performance/debug work, the long `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL` tables are especially relevant because they define event selector IDs consumed by counters and trace tooling. The provided chunk starts and ends mid-file, so include guards, earlier enum context, and following definitions are not visible here.

### Chunk 3: `chunk-ecfd1eaa8511-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h`

Partial header chunk containing AMD Vega10 GPU hardware enumeration constants. It is almost entirely declarative: `#define` values and `typedef enum` blocks mapping register fields, packet/event values, shader opcodes, cache/perf counter selectors, texture formats, raster/depth/stencil modes, and memory/cache policy selectors to exact numeric encodings.

**Purpose:** provide symbolic names for Vega10 hardware programming values used by DRM/AMDGPU code and binary-facing GPU command/register tooling. The constants are hardware ABI-like: their numeric values encode command processor state, shader instruction fields, performance monitor selectors, primitive topology, cache behavior, and texture/depth/raster formats.

**Important symbols/configuration:**
- SQ/shader constants: instruction encoding masks such as `SQ_ENC_SOP1_BITS/MASK/FIELD`, opcode groups for `SOP1`, `SOP2`, `SOPK`, `SOPC`, `SOPP`, `VOP1`, `VOP2`, `VOP3`, `VOP3P`, `VINTRP`, `DS`, `SMEM`, `MUBUF`, `MTBUF`, `MIMG`, `FLAT`, `EXP`.
- Shader register/source selectors: `SQ_SGPR0`, `SQ_VGPR0`, `SQ_SRC_LITERAL`, `SQ_SRC_VCCZ`, `SQ_SRC_EXECZ`, `SQ_EXEC_LO/HI`, `SQ_VCC_LO/HI`, `SQ_TTMP0..15`, `SQ_HW_REG_*`.
- VGT/IA draw pipeline enums: primitive topology/source/index types, event types like `CACHE_FLUSH_TS`, `CS_PARTIAL_FLUSH`, `THREAD_TRACE_START/STOP`, `BOTTOM_OF_PIPE_TS`, `ENABLE_NGG_PIPELINE`, plus VGT/IA/WD performance selectors.
- Cache/texture path selectors: `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `TCC_PERF_SEL`, cache policy enums, DSM/watch mode enums.
- CP/GRBM enums: ring/pipe/ME ids, perf monitor states, CP perf selectors, config/uconfig/context/persistent register-space ranges.
- Render backend and raster enums: `SX_*`, `DB_*`, `PA/SC/SU_*` performance counters, stencil/depth compare/z-order controls, raster config mapping enums.
- Texture/vertex resource enums: `TEX_*`, `TVX_DATA_FORMAT`, `TVX_INST`, swizzle/destination/source selection, sampler/filter/clamp/dimension settings.
- The chunk ends inside `RMIPerfSel`, so that enum is incomplete in the provided view.

**Dependencies:** no includes or external symbols are visible in this chunk. These names are plain C preprocessor macros and C enums, so consumers depend only on textual inclusion of the header. The file path indicates AMD DRM Vega10 hardware support, but usage sites are not visible here.

**Integration role:** this header acts as a shared numeric vocabulary between higher-level driver code and hardware packet/register programming. It likely supports command emission, register field setup, shader/disassembler-related handling, performance counter selection, and hardware diagnostics. The shader opcode sections are especially relevant to binary tooling because the constants define exact instruction encodings and operand selector values.

**Risks:**
- Values are hardware contracts; changing names is usually low risk for binaries, but changing numeric values would break command/register programming.
- Heavy global macro namespace: generic names such as `SQ_F`, `SQ_LT`, `POINTLIST`, `LINESTRIP`, `ForceControl`, and `PerfCounter_Vals` can collide with other headers.
- Some macros repeat names, e.g. `SQ_F`, `SQ_LT`, `SQ_EQ`, etc. appear under both integer and float comparison groups with matching values here; this relies on identical redefinition behavior.
- Reserved/sparse values are intentional. Code must not assume dense enum ranges unless a count macro explicitly supports it.
- Visible typo-like symbol `DB_PEFF_SEL_prezl_tile_mem_stall` differs from surrounding `DB_PERF_SEL_*`; consumers may depend on the misspelled name.
- This chunk starts and ends mid-file, so include guards, file-level comments, earlier enum definitions, and the completion of `RMIPerfSel` are unavailable.

**Study notes:** read this as generated hardware-description data, not as algorithmic code. The key learning value is mapping GPU pipeline domains to their hardware encodings: VGT for geometry/topology/events, SQ for shader ISA encodings, TCP/TCC/TA/TD for texture/cache/memory behavior, CP/GRBM for command processor/global status, SX/DB/PA/SC for render backend/raster/depth stages. Treat every hex literal as semantically significant.

### Chunk 4: `chunk-ecfd1eaa8511-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_enum.h`

Partial view of a generated-style AMD Vega10 hardware enum header. This chunk defines numeric selector constants used by driver code to program or interpret GPU hardware blocks, mainly performance counter event selectors and a few display/XDMA constants. Values are explicit hex encodings, so the ABI-relevant content is the exact mapping from symbolic names to register-programmed integers.

Important symbols visible here include the tail of `RMIPerfSel`, `IH_PERF_SEL`, `SEM_PERF_SEL`, `SDMA_PERF_SEL`, `ROM_SIGNATURE`, `ENUM_XDMA_LOCAL_SW_MODE`, `ENUM_XDMA_SLV_ALPHA_POSITION`, `ENUM_XDMA_MSTR_ALPHA_POSITION`, and `ENUM_XDMA_MSTR_VSYNC_GSL_CHECK_SEL`. `IH_PERF_SEL` is large and structured around interrupt handler ring-buffer events, including RB0/RB1/RB2 full/overflow/write-pointer/read-pointer events, per-VF variants for VF0-VF15, client interrupt selectors, and reserved numeric holes up to `0x1ff`. `SEM_PERF_SEL` covers semaphore/request arbitration events for SDMA, UVD, VCE, ACP, ISP, VP8, CPG/CPC engines, memory controller, and ATC/XNACK activity. `SDMA_PERF_SEL` covers DMA engine activity such as ring-buffer state, command FIFO state, memory read/write counts, semaphore and interrupt handshakes, copy engine stalls, doorbells, context changes, invalidation, ATCL2 responses, and tag delay counters.

Dependencies are minimal in this chunk: it is a C header containing typedef enums and one `#define`, with no includes or function declarations visible. Its consumers are expected to include the header and pass these constants into Vega10 register fields, performance monitor setup paths, interrupt diagnostics, or low-level hardware programming code.

Integration role is hardware binding rather than algorithmic logic. The enum names document hardware event selector spaces for distinct IP blocks: RMI, IH, SEM, SDMA, SMUIO, XDMA common/slave/master. The explicit reserved entries are important because they preserve selector numbering and prevent accidental compaction by maintainers or generators.

Risks are mostly maintenance and correctness risks. Renumbering, deleting reserved values, or reusing a selector name would silently program the wrong hardware event. Some sequences have gaps, such as `SDMA_PERF_SEL_*` skipping values like `0x16`, `0x17`, `0x24`, `0x2c`, `0x2d`, `0x2f`, `0x30`, and jumping to `0xfe`/`0xff`; code must not assume every enum is dense. The first visible line appears to be a truncated symbol fragment from the previous chunk, so this is not a standalone parseable view of the whole file.

Study notes: treat this file as register ABI data. When reading related driver code, look for these enum names being written into performance counter select registers or debug tooling. For compiler or parser exercises, this chunk is useful because it includes large C enum blocks, explicit integral initializers, reserved identifiers, repeated patterned names, a macro constant, and a final include guard terminator.
