# Research: sources/bpf-next/sound/soc/sof/stream-ipc.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/stream-ipc.c`
- Purpose: generic mailbox-based stream-position support plus per-stream private state allocation for PCM streams.
- Important symbols/config: local `struct sof_stream` stores `posn_offset`; `sof_ipc_msg_data()` reads either a global DSP mailbox or a stream-specific mailbox area; `sof_set_stream_data_offset()` validates offset alignment against `sizeof(struct sof_ipc_stream_posn)`.
- Dependencies/integration/risks: integrates with `snd_sof_pcm_stream`, ALSA runtime `private_data`, and mailbox helpers from SOF core. Visible risk: both PCM and compressed paths depend on `runtime->private_data` being populated with subsystem-specific structs, so ordering of open/close matters and closed streams return `-ESTRPIPE`.
