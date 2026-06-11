# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.c`
- Purpose: main cx18 AV decoder subdevice implementation: register access, initialization, standard/input/audio routing, scaling, streaming, logging, and control registration.
- Important symbols: `cx18_av_write/read` helpers map byte/word access into cx18 register space; `cx18_av_initialize()` loads firmware and programs PLL/AFE/video defaults; `cx18_av_std_setup()` computes timing/filter/subcarrier values per TV standard; `set_input()` configures mux/AFE for composite/s-video/component/audio source combinations; V4L2 ops cover tuner/audio/video/vbi/pad control; `cx18_av_probe()` registers the subdevice and controls.
- Dependencies: cx18 core register IO, card definitions, V4L2 subdev/control framework, audio helper ops from `cx18-av-audio.c`, VBI helpers not shown here.
- Integration role: central analog AV decoder layer used by the broader cx18 encoder driver.
- Risks: extensive magic register programming and standard-specific timing math; input encoding packs multiple channel selections into bitfields and is easy to misuse; several paths assume only `MEDIA_BUS_FMT_FIXED` and interlaced analog video semantics.
- Study notes: this file is the best entry point for understanding cx18 analog front-end behavior; `cx18_av_probe()` shows all exposed controls and default inputs.
