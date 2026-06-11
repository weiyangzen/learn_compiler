# Research: sources/bpf-next/sound/firewire/tascam/amdtp-tascam.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/amdtp-tascam.c`
- Purpose: Implements the TASCAM-specific AMDTP payload format for PCM and in-band status messages.
- Important symbols: `struct amdtp_tscm`; `amdtp_tscm_set_parameters()` sets data-channel count, adding 2 extra channels on incoming stream; `write_pcm_s32()`/`read_pcm_s32()` marshal 24-bit-in-32-bit PCM; `read_status_messages()` caches control/status words and queues hwdep change events; `amdtp_tscm_init()` selects format code and context payload processor.
- Dependencies: Generic AMDTP stream engine, PCM runtime buffers, `struct snd_tscm` state queue/hwdep.
- Integration role: Transport/data-plane implementation consumed by `tascam-stream.c`.
- Risks: Status event filtering uses hard-coded index/mask rules; queue insertion has no full-queue handling; packet layout assumptions are device-specific.
- Study notes: Incoming tx packets carry both PCM and device state; the first data channel is treated as an event counter in capture direction.
