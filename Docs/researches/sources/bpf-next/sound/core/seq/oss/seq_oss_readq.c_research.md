# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_readq.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_readq.c`
- Purpose: fixed-size ring queue for events returned from the OSS emulation to readers.
- Important symbols: constructor/destructor, `snd_seq_oss_readq_put_event`, `snd_seq_oss_readq_pick/free`, `snd_seq_oss_readq_wait`, timestamp insertion, and sysex dumping via `snd_seq_dump_var_event`.
- Dependencies/integration: stores `union evrec` records, used by MIDI input conversion and echo handling; exposes `midi_sleep` waitqueue for blocking read/poll.
- Risks: queue capacity is `maxlen - 1` effectively; overflow returns `-ENOMEM` and drops events. `snd_seq_oss_readq_wait()` wakes when `qlen > 0 || head == tail`, where `head == tail` is also true for empty queue, so the predicate is unusual and worth validating.
- Study notes: timestamps are inserted as synthetic OSS events, with different encodings for synth vs music mode.
