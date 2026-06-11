# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fbsr.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fbsr.c`
- Purpose: r570 suspend/resume implementation for framebuffer state and BAR2-backed instance memory.
- Important symbols: `r570_fbsr_suspend_channels`, `r570_fbsr_resume`, `r570_fbsr_init`, `r570_fbsr_suspend`, table `r570_fbsr`.
- Dependencies: instmem/bar/gsp/mmu internals, `nvrm/fbsr.h`, `nvrm/fifo.h`, and shared r535 helpers like `r535_fbsr_resume` and `r535_fbsr_memlist`.
- Integration role: extends the generic r535 suspend pipeline with generation-specific channel scheduling control and explicit BAR2 save/restore sequencing.
- Risks: suspend ordering is delicate: channels must stop, instance memory must be saved, BAR2 must be disabled, RM FBSR must be initialized, then resume must reverse that exactly.
- Study notes: this code makes r570 more BAR/instmem aware than the generic r535 GSP core; it preserves both boot and regular instance objects.
