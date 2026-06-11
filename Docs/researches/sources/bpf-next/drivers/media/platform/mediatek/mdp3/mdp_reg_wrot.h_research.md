# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wrot.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wrot.h`
- Purpose: WROT register map and masks for rotated writeback.
- Important symbols: control/reset/crop/target size/offset/stride/base address/pre-ultra/scan-10bit/pending-zero registers.
- Dependencies: WROT component ops and platform feature flags.
- Integration role: main rotated output DMA block in many MDP3 pipelines.
- Risks: 10-bit, filter, and DMA-DCM behavior is highly SoC-dependent and controlled by scattered magic bits.
- Study notes: separate Y/C/V offsets and strides make this block the richest writeback endpoint in the visible code.
