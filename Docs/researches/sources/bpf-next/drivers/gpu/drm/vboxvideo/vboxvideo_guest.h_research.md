# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_guest.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_guest.h`
- Purpose: guest-side public header for VBVA/HGSMI helper interfaces and per-screen VBVA buffer context.
- Important symbols: `struct vbva_buf_ctx`; prototypes for `hgsmi_*`, `vbva_*`, and display/input-mode helpers.
- Dependencies/configuration: includes `genalloc.h` and `vboxvideo.h`.
- Integration role: thin interface boundary between higher-level mode/IRQ code and low-level HGSMI/VBVA transport implementations.
- Risks: no logic here; correctness depends on consistent use of `vbva_buf_ctx` fields across transport code.
- Study notes: `vbva_buf_ctx` tracks ring-buffer offset/length, overflow state, current record, and mapped `struct vbva_buffer *`.
