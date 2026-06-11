# Research: sources/bpf-next/drivers/media/usb/stk1160/Makefile

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/stk1160/Makefile`
- Purpose: object composition for the STK1160 driver.
- Important symbols: `stk1160-y := stk1160-core.o stk1160-v4l.o stk1160-video.o stk1160-i2c.o stk1160-ac97.o`, then `obj-$(CONFIG_VIDEO_STK1160) += stk1160.o`.
- Integration role: splits the driver cleanly into USB core, V4L2/vb2 front-end, isochronous transport, I2C bridge, and AC97 setup.
