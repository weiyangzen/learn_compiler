# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.h`
- Purpose: Shared MDP4 KMS definitions, register read/write helpers, pipe/flush/IRQ mapping helpers, and public init prototypes.
- Important symbols: `struct mdp4_kms`; inline helpers `mdp4_write/read`, `pipe2flush()`, `ovlp2flush()`, `dma2irq()`, `dma2err()`, `mixercfg()`, `mdp4_pipe_caps()`.
- Dependencies/integration: Includes `mdp4.xml.h` register definitions and generic MSM/MDP KMS headers; helper mappings are consumed across CRTC, plane, encoder, and IRQ code.
- Risks: several mappings are hard-coded and partial, notably `dma2err(DMA_S) -> 0 /* ??? */`; `mixercfg()` warns on invalid pipe but otherwise returns partially modified config.
- Study notes: This header captures most MDP4 hardware encoding conventions used by the rest of the driver.
