# Research: sources/bpf-next/include/sound/hdaudio_ext.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hdaudio_ext.h`
- Extension layer for HD-audio enhanced capabilities used by ASoC-style HDA controllers/codecs.
- Important symbols: extended bus init/exit, `hdac_ext_stream`, `hdac_ext_link`, PP/multi-link helpers, decouple/coupled stream management, and `HDA_CODEC_REV_EXT_ENTRY`.
- Dependencies: core `hdaudio.h` and controller capability definitions from `hda_register.h`.
- Integration role: adds processing-pipe, link-vs-host stream separation, and extended-link power/refcount APIs needed on newer Intel-style DSP/HDA platforms.
- Risks/study notes: decoupled host/link state introduces another axis of lifetime/locking complexity; callers must keep `type` ownership straight when assigning/releasing streams.
