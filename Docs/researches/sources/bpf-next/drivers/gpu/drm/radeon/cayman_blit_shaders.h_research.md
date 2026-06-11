# Research: sources/bpf-next/drivers/gpu/drm/radeon/cayman_blit_shaders.h

Source group: `group-001773-ff22fb2242d9`
Grouped report: `Docs/researches/groups/group-001773-ff22fb2242d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cayman_blit_shaders.h`

Purpose: Statically generated default 3D-engine state used for blit operations on Cayman-class hardware, avoiding linkage to the full 3D driver.

Important symbols/configuration:
- `cayman_default_state[]` is a command/register state stream containing packet headers and register payloads for DB, PA, SPI, SQ, VGT, and CB setup.
- Comments annotate many payload words with register names such as `DB_RENDER_CONTROL`, `PA_SC_CLIPRECT_0_TL`, `SPI_PS_IN_CONTROL_0`, `CB_COLOR_CONTROL`, `VGT_VERTEX_REUSE_BLOCK_CNTL`.
- `cayman_default_size` exposes `ARRAY_SIZE(cayman_default_state)` for callers.

Dependencies:
- Relies on `u32` and `ARRAY_SIZE`.
- Intended for code that submits these words directly to the GPU command processor / ring as prebuilt state.

Integration role:
- Provides binary-tooling-relevant baked GPU state for a blit path in the DRM driver.
- Encapsulates shader/state boilerplate so the memory-copy/blit path can reuse the 3D engine without importing a full rendering stack.

Risks:
- The table is opaque binary-like data; small edits are hard to review and easy to break.
- Because this is hand-generated static state, drift from hardware expectations or packet format changes would be hard to detect without hardware testing.
- No symbolic packet-builder abstraction here, so consumers must trust ordering and sizing exactly.

Study notes:
- Treat this header as firmware-like data, not normal control logic.
- The leading `0xc0..6900` words are packet headers; the following words are the register payload blocks they describe.
- Comments are the only local documentation, so they are the primary guide for mapping offsets to graphics-pipeline state.
