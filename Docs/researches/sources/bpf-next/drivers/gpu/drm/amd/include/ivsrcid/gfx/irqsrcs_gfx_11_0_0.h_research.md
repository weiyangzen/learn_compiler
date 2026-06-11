# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_11_0_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_11_0_0.h`
- Purpose: GFX11.0.0 interrupt source map, extending older CP/GRBM/SQ IDs with UTCL2, SDMA-family, and FED/error events.
- Important symbols/configuration: new low-number entries `UTCL2_FAULT`, `UTCL2_DATA_POISONING`, `MEM_ACCES_MON`; a contiguous SDMA block `48..67`; `RLC_GC_FED_INTERRUPT`; then the familiar CP/GRBM/SQ range starting at `177`.
- Dependencies/integration: shared by interrupt decode logic spanning graphics, memory-translation, and SDMA-related faults for GFX11 ASICs.
- Risks: this header mixes events from multiple functional units under a “gfx” namespace, so callers must not assume all IDs are CP-local. Naming is stable, but some comments imply semantic overlap with other generation-specific SDMA headers.
- Study notes: the major generational change here is broadening the table beyond classic CP interrupts. The split between low-number UTCL2/SDMA events and high-number CP events is the key structural pattern.
