# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-controls.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-controls.c`
- Purpose: implements `cx2341x_handler_ops` callbacks that translate generic encoder-control changes into CX18-specific side effects.
- Important functions: `cx18_s_stream_vbi_fmt()` enables/disables IVTV-style sliced-VBI insertion into MPEG PS streams and lazily allocates per-frame insertion buffers; `cx18_s_video_encoding()` updates the A/V decoder subdev format for MPEG-1 half-width encoding; `cx18_s_audio_sampling_freq()` propagates codec sample-rate changes to audio hardware; `cx18_s_audio_mode()` stores dualwatch stereo mode.
- Dependencies/integration: bridges the cx2341x control handler, V4L2 subdev interface, and driver VBI state; `cx18_cxhdl_ops` is installed during core device init.
- Risks/study notes: buffer allocation failure partially mutates VBI insertion state and must unwind carefully; VBI insertion is restricted to specific stream/container types by policy here, not by a capability query.
