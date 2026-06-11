# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_blit_shaders.h

Source group: `group-001796-4993da402cbd`
Grouped report: `Docs/researches/groups/group-001796-4993da402cbd_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_blit_shaders.h`
Purpose: embeds the default PM4 clear-state packet stream for SI graphics rings.

Important symbols/configuration:
- `si_default_state[]` is not shader code despite filename; it is a prebuilt sequence of `PACKET3_SET_CONTEXT_REG`-style dwords and register payloads that initialize DB/PA/VGT/CB state, scissors, viewport bounds, blending defaults, AA mask, and similar context registers.
- `si_default_size` is `ARRAY_SIZE(si_default_state)`.

Dependencies/integration role:
- Included by `si.c`.
- Consumed directly in `si_cp_start()`, where the driver emits a preamble, writes this array into the graphics ring, ends the preamble, then issues `PACKET3_CLEAR_STATE`.
- This array effectively defines the driver’s baseline graphics context after CP startup.

Risks:
- Packet stream is positional and opaque; a single dword change can desynchronize subsequent packets/register writes.
- Register comments help, but there is no generated metadata or validation in this header.
- Because this is ring-emitted state, bugs may appear as rendering corruption rather than immediate init failures.

Study notes:
- Read together with `si_cp_start()`. The header only makes sense in the context of preamble emission and clear-state setup.
- Useful mental model: this file is a baked hardware state image, not procedural logic.
