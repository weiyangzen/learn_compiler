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
