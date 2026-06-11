## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

**Purpose:** Hardware register-offset header for AMD DCN 3.5.1 display/audio blocks. It defines preprocessor constants mapping register or indexed-register names to MMIO/register offsets plus `_BASE_IDX` selector values used by AMDGPU display driver register access macros.

**Important symbols/configuration:**
- Header guard: `_dcn_3_5_1_OFFSET_HEADER`.
- `reg*` symbols describe direct register offsets, usually paired with `reg*_BASE_IDX`.
- `ix*` symbols describe indexed register addresses for Azalia/HDA codec, endpoint, stream, CRC, descriptor, and sink-info spaces.
- Visible blocks include:
  - HDA/Azalia controller registers: `regGLOBAL_CAPABILITIES`, `regCORB_*`, `regRIRB_*`, `regAZALIA_*`.
  - Audio streams/endpoints: `AZF0STREAM0..15`, `AZF0ENDPOINT0..7`, `AZF0INPUTENDPOINT0..7`.
  - DCCG clock/display timing registers: pixel-rate controls, DTO phase/modulo, DSC/DPP clocks, audio DTOs, vsync counters.
  - DMU/DMCUB registers: power-gating domains, interrupt routing, mailbox/inbox/outbox, scratch registers, memory regions, fault addresses.
  - MMHUBBUB/MCIF writeback and hubbub VM/security/warmup registers.
  - DCHUBBUB SDPIF and return-path registers near the end of the visible chunk.

**Dependencies:** This file has no C includes and no executable logic. Its consumers must provide register access infrastructure that interprets offsets and base indices. The symbol naming convention implies integration with AMD display register-list macros that concatenate `reg` and `_BASE_IDX` definitions.

**Integration role:** Acts as an ASIC-specific ABI map between driver code and DCN 3.5.1 hardware. Higher-level DC/DMU/DMCUB/HDA code can use stable symbolic names instead of literal offsets, while selecting the correct register aperture through `_BASE_IDX`.

**Risks:**
- Offset correctness is critical; a wrong constant can direct writes to unrelated hardware registers.
- Many aliases intentionally share offsets, such as version fields or index/data-style registers. Consumers must know bitfields from companion mask/shift headers, not this file alone.
- The chunk ends mid-definition at `regDCHUBBUB_DET3_CTRL`, so the source file is incomplete here and later register blocks or the closing guard are unavailable.
- Repeated endpoint/stream blocks are easy to misuse by copy/paste because names differ mainly by numeric instance.

**Study notes:**
- Treat this as generated hardware description data, not hand-written control flow.
- Distinguish direct `reg*` offsets from indexed `ix*` addresses.
- Pair every direct register with its `_BASE_IDX` when studying call sites.
- For behavior, look for consumers of these symbols and companion mask/shift headers; this file only names addresses, not field semantics.
