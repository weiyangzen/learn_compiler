# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cikd.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cikd.h`
- Purpose: hardware-definition header for CIK, mixing register offsets, bitfield macros, PM4 packet encodings, SDMA packet encodings, display-format constants, and raster/tile configuration helpers.
- Important symbols/configuration: defines display register block offsets (`CRTC*`, `HPD*`, `AUD*`), PM4 packet constructors (`PACKET0`, `PACKET3`, opcode constants), SDMA packet constructor/opcodes (`SDMA_PACKET`, `SDMA_OPCODE_*`), `SDMA_MAX_INSTANCE`, and many display/tile-format enumerations used across CIK display/GFX/DMA code.
- Dependencies: consumed widely by CIK GFX/SDMA/display code; assumes other `REG_SET_FIELD`-style helpers and generated register headers exist.
- Integration role: acts as the shared symbolic ABI for command stream generation and low-level hardware programming.
- Risks: this file is effectively protocol definition. Any mismatch between these macros and hardware packet formats would corrupt command streams. It also mixes multiple domains in one header, so accidental cross-domain inclusion is easy.
- Study notes: treat PM4 and SDMA portions as command ABI references. The packet macros are especially important when reading ring emit code in `cik_sdma.c` and other CIK GFX files.
