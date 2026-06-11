# Research: sources/bpf-next/drivers/media/dvb-frontends/au8522_decoder.c

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_decoder.c`
- Purpose: analog video-decoder/V4L2 subdevice side of the AU8522, including CVBS/S-Video routing, decoder register presets, audio setup, V4L2 controls, and subdevice probe/remove.
- Important symbols: large preset tables `filter_coef[]` and `lpfilter_coef[]`; mode setup helpers `au8522_setup_cvbs_mode`, `au8522_setup_svideo_mode`, `set_audio_input`; V4L2 ops `s_stream`, `s_video_routing`, `s_audio_routing`, `s_std`, `g_tuner`.
- Dependencies: V4L2 subdev/control framework, Linux I2C/delay, public `au8522.h`, and unseen `au8522_priv.h` for register constants/state layout.
- Integration role: binds as an I2C V4L2 subdevice, shares the AU8522 chip state with digital code, and switches the shared hardware into analog decoder mode when streaming starts.
- Risks: heavy reliance on magic register tables with sparse rationale; some comments admit uncertainty or Windows-derived behavior. The probe path hardcodes `state->config.demod_address = 0x8e >> 1`, which may override caller expectations.
- Study notes: this file is primarily register programming policy rather than reusable logic; when tracing behavior, separate video-input routing, decoder defaults, and audio-input setup because they are staged independently.
