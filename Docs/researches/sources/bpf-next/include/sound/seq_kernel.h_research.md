# Research: sources/bpf-next/include/sound/seq_kernel.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_kernel.h`
- Purpose: main in-kernel ALSA sequencer API surface.
- Important symbols/config: global limits such as `SNDRV_SEQ_MAX_QUEUES`, `SNDRV_SEQ_MAX_CLIENTS`, `SNDRV_SEQ_MAX_PORTS`, `SNDRV_SEQ_MAX_EVENTS`, and `SNDRV_SEQ_MAX_HOPS`; `struct snd_seq_port_callback` defines subscribe/use/event_input hooks; kernel-client APIs create/delete clients, enqueue/dispatch/control events; inline `snd_seq_event_packet_size()` switches to `snd_seq_ump_event` for UMP events.
- Dependencies/integration/risk: used by kernel sequencer clients and ports, plus OSS emulation/autoload. Risks include event-size handling for mixed classic/UMP traffic, hop-limit enforcement, and callback reentrancy in `event_input`.
