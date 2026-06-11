# Research: sources/bpf-next/include/sound/ump_msg.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/ump_msg.h`
Purpose: message-format definitions for UMP MIDI1/MIDI2/System/Stream packets. It enumerates status/controller codes and provides packed big-/little-endian-aware structs/unions for 32/64/128-bit message layouts; it is self-contained and ABI-like. Risks/study notes: packed bitfields are compiler/endian sensitive by nature, so any code using these structs must be careful about portability assumptions and may prefer raw-word helpers in hot paths.
