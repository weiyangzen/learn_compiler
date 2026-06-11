# Research: sources/bpf-next/drivers/pcmcia/topic.h

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/topic.h`
Toshiba ToPIC95/97/100 quirk header for Yenta. It defines controller-specific registers and provides `topic97_zoom_video`, `topic97_override`, and `topic95_override` to enable 3.3V support, set zoom video, and disable problematic write buffers on some early revisions. Dependencies are Yenta config/ExCA helpers and PCI config access. Study note: unlike TI/Ricoh, this quirk layer is comparatively small and focused on power/ZV/bridge-buffer behavior.
