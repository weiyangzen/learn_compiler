# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-format.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-format.h`
- Purpose: MMAL elementary-stream format structure definitions, including host-local and remote/wire representations.
- Key symbols: `mmal_audio_format`, `mmal_video_format`, `mmal_subpicture_format`, union `mmal_es_specific_format`, local `struct mmal_es_format_local`, remote `struct mmal_es_format`.
- Dependencies: `struct s32_fract` and `mmal_rect`; remote form replaces pointers with `u32` handles/offsets.
- Integration role: defines the ABI boundary for encoding/port format negotiation with VideoCore MMAL components.
- Risks/study notes: the local-vs-remote split is the key detail here; pointer fields in local form become 32-bit protocol fields in remote form, so structure confusion would be fatal.
