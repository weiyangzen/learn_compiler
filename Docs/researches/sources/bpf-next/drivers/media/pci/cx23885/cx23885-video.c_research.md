# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-video.c

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-video.c`
- Purpose: analog video/VBI V4L2 capture implementation, including format negotiation, input/audio routing, tuner controls, DMA buffer queueing, IRQ handling, and device registration.
- Important symbols/configuration: module params `video_nr[]`, `vbi_nr[]`, `video_debug`, `irq_debug`, `vid_limit`; pixel format table `formats[]`; queue ops `cx23885_video_qops`; ioctl table `video_ioctl_ops`; mux helpers `cx23885_video_mux`, `cx23885_audio_mux`, Flatiron audio helpers.
- Dependencies: V4L2 core/ioctl/subdev APIs, VB2 DMA-SG, core DMA/RISC helpers, VBI module, optional tuner subdevices, optional debug ioctl helpers, ALSA registration.
- Integration role: exposes `/dev/video*` and `/dev/vbi*`, drives the cx25840 AV core via subdev calls, configures analog tuner/audio routing, and handles analog DMA completion/error interrupts.
- Risks: substantial board-specific exceptions for tuner capabilities and audio routing; `vid_limit` is declared but not used in visible code; field-order logic in `buffer_prepare` is subtle and board-dependent (`force_bff` workaround); analog and hybrid board behavior diverges heavily.
- Study notes: follow `cx23885_video_register` for registration order; `cx23885_set_freq_via_ops` shows hybrid boards reusing DVB tuner ops for analog tuning; Flatiron access occurs over internal I2C bus 3 and only for some audio-input cases.
