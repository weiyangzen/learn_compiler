# Research: sources/bpf-next/drivers/media/pci/saa7146/mxb.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7146/mxb.c`
Fuller-featured SAA7146 driver for the Multimedia eXtension Board, combining video, VBI, tuner, audio routing, mute control, and initialization of several external I2C chips. Important symbols include `mxb_inputs`, `mxb_audios`, TEA6420 routing tables, `struct mxb`, helper macros for subdev calls, `mxb_probe()/mxb_init_done()/mxb_attach()`, `std_callback()`, and the large `mxb_saa7740_init` table; it depends on `saa7146_vv`, tuner/V4L2 subdevices (`saa7111`, `tda9840`, `tea6415c`, `tea6420`, `tuner`), and optional VBI support via board revision. Risks/study notes: hardware setup is register- and routing-table-heavy, the “sound arena module” path can disable IRQ-driven I2C dynamically, audio/video routing state is spread across multiple chips, and a failed subdevice probe aborts the whole board.
