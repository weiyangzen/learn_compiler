# Research: sources/bpf-next/sound/pcmcia/vx/vxpocket.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/vx/vxpocket.h`
- Purpose: private header for the VXpocket driver, defining per-card state and register bit constants.
- Important symbols: `struct snd_vxpocket` extends `struct vx_core` with port base, mic state, software register shadows, card index, and `pcmcia_device *`; `to_vxpocket()` is the core/container cast helper.
- Dependencies: `sound/vx_core.h` and PCMCIA headers.
- Integration role: shared contract between `vxpocket.c`, `vxp_ops.c`, and `vxp_mixer.c`; exported low-level hooks and mic-control helpers are declared here.
- Risks: `regCDSP` and `regDIALOG` shadow write-only or stateful registers, so any direct hardware writes outside these helpers can desynchronize state.
- Study notes: constants are split between CDSP, MEMIRQ, and DIALOG register semantics; the comments distinguish read vs write meaning for overlapping bits.
