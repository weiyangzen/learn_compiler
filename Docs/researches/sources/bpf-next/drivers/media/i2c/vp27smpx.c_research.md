# Research: sources/bpf-next/drivers/media/i2c/vp27smpx.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/i2c/vp27smpx.c`
Small legacy V4L2 I2C subdevice for a VP27SMPX audio decoder, mainly switching tuner audio modes by sending a fixed 3-byte command. Important symbols are `struct vp27smpx_state`, `vp27smpx_set_audmode`, tuner/video ops for radio vs TV mode, and the minimal `g_tuner` capability reporting. It integrates as an analog-TV/radio audio subdevice with almost no state beyond `radio` and `audmode`; risks are lack of readback/verification, silent behavior differences in radio mode, and dependence on successful raw I2C writes. Study notes: this is mostly an adapter from V4L2 tuner calls to one device-specific control message.
