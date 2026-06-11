# Research: sources/bpf-next/sound/core/seq/seq_virmidi.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_virmidi.c`
- Purpose: virtual rawmidi device backed by a sequencer client/port, allowing sequencer endpoints to appear as ordinary rawmidi devices.
- Important symbols: `snd_virmidi_init_event()`, `snd_virmidi_dev_receive_event()`, `snd_virmidi_event_input()`, input/output trigger/open/close functions, `snd_vmidi_output_work`, `snd_virmidi_dev_attach_seq()/detach_seq()`, `snd_virmidi_new()`.
- Dependencies: rawmidi core, sequencer kernel APIs, MIDI event codec, workqueues, and `sound/seq_virmidi.h`.
- Integration role: dispatch mode creates its own kernel sequencer client/port; input sequencer events are decoded into rawmidi receive buffers for all opened readers, and outgoing rawmidi bytes are encoded into sequencer events by a work item.
- Risks/study notes: dispatch-mode output is dropped when there are no sequencer subscribers; each opened file gets its own parser/state, which avoids cross-open stream interference; input-open allocates a parser with `bufsize=0` because that side only decodes sequencer events to bytes, not bytes to events.
