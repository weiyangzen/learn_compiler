# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_blit_shaders.h

Source group: `group-001777-39394f93286a`
Grouped report: `Docs/researches/groups/group-001777-39394f93286a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_blit_shaders.h`
- Purpose: embeds a statically generated Evergreen 3D state table used for DRM blit operations without importing the full 3D driver state-generation stack.
- Important symbols/configuration:
  - `evergreen_default_state[]` is a packed stream of packetized register writes and values, covering DB/PA/SX/SPI/VGT/CB/SQ state needed for simple blits.
  - `evergreen_default_size` is `ARRAY_SIZE(evergreen_default_state)` and is consumed by CP startup code.
  - Comments identify intended register targets, which is crucial because the array itself is opaque command-stream data.
- Dependencies:
  - Requires `u32` and packet/register encoding conventions expected by the Radeon command processor.
  - Consumed directly by `evergreen_cp_start()` in `evergreen.c`, which wraps it between `PACKET3_PREAMBLE_BEGIN_CLEAR_STATE` / `END_CLEAR_STATE`.
- Integration role:
  - Provides a prebuilt clear/default GPU context for blit paths and early CP initialization, allowing KMS/DRM code to submit copy/blit workloads through the 3D engine.
  - Keeps hardware setup deterministic and local to the DRM driver at the cost of readability and flexibility.
- Risks:
  - The state table is hard to audit: semantic errors are encoded as raw packet words and only partially documented by inline comments.
  - Any mismatch between register expectations and ASIC family behavior can break blits or CP init without type-level protection.
  - Because this is static binary-like data in C, changes are error-prone and should be verified against packet formats and register specs.
- Study notes:
  - Treat this file as firmware-like data, not ordinary control logic.
  - The most useful way to study it is alongside `evergreen_cp_start()`, which shows exactly when and why the table is emitted.
