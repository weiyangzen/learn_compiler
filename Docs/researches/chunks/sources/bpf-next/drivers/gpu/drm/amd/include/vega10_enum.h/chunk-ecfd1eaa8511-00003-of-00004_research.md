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
