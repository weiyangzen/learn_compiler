# Research: sources/bpf-next/sound/drivers/opl3/opl3_voice.h

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_voice.h`
Purpose: shared internal header for the OPL3 driver family.

Key symbols/config: function prototypes for sequencer lifecycle, MIDI callbacks, drum helpers, and optional OSS hooks; extern declarations for `snd_opl3_regmap`, `use_internal_drums`, and `opl3_ops`.

Dependencies: includes `sound/opl3.h` and gates OSS declarations with `CONFIG_SND_SEQUENCER_OSS`.

Integration role: centralizes cross-file contracts among `opl3_{seq,midi,drums,oss,synth,lib}.c`.

Risks/study notes: this header is the internal API surface; mismatches here would break multiple translation units, especially the optional OSS/no-OSS split.
