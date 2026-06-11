# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.h`
Purpose: PSP-side state, GPU shared-memory descriptors, TA firmware metadata, and public PSP RAS APIs. Important symbols: `struct gpu_mem_block`, `struct ras_psp_ctx`, `struct ras_ta_ctx`, `struct ras_psp_ta_load`, `struct ras_psp_ta_unload`; integration role is the schema tying together platform allocators, PSP ring transport, and TA session lifecycle; study note: `gpu_mem_block.ref_count` implements local borrowing over externally allocated VRAM buffers.
