# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_0_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_0_0.h`
- Purpose: GFX12.0.0 interrupt IDs, largely following the GFX11 layout with small numeric/semantic updates.
- Important symbols/configuration: retains `UTCL2_FAULT`, `UTCL2_DATA_POISONING`, `MEM_ACCES_MON`, SDMA events `48..66`, `SDMA_FENCE 70`, `RLC_GC_FED_INTERRUPT`, and the standard CP/GRBM/SQ block. Comments are compact and normalized.
- Dependencies/integration: header-only ID map for GFX12 interrupt decode logic; likely paired with context decoding elsewhere, since this file exposes only source IDs.
- Risks: close similarity to GFX11 makes copy/paste reuse tempting; however `SDMA_FENCE` is `70` here, not `67` as in GFX11. Any generic code that hardcodes generation-agnostic IDs would be brittle.
- Study notes: best read as an evolutionary delta from GFX11 rather than a fresh design. The low-number fault/SDMA region is where generation-specific drift appears first.
