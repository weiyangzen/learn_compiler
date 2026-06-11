# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec.h

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cirrus_scodec.h`
Minimal public header exporting `cirrus_scodec_get_speaker_id()`. Integration role is to decouple generic speaker-ID GPIO parsing from specific Cirrus amp drivers and from tests. Risk is negligible; the notable point is API surface size is intentionally tiny.
