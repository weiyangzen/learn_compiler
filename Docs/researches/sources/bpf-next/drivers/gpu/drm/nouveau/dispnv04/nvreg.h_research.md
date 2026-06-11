# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/nvreg.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/nvreg.h`
- Purpose: Register and bitfield definitions for legacy NVIDIA display/GPU blocks used by `dispnv04`.
- Important symbols/configuration: Address-space constants for PMC/PBUS/PCRTC/PRAMDAC/PTV/etc., VGA CRTC indices, FP timing registers, TMDS access registers, TV/overlay blocks, and many per-bitfield definitions.
- Dependencies/integration: Core register dictionary used by `hw.*`, DFP/TV code, overlay code, and state save/restore logic.
- Risks: This is effectively the hardware ABI for the whole legacy display path; mistakes here misprogram hardware everywhere. Several definitions represent inferred semantics rather than vendor-documented contracts.
- Study notes: Use it as a reference, not a narrative. When reading code, map magic register writes back here to understand block ownership and field meaning.
