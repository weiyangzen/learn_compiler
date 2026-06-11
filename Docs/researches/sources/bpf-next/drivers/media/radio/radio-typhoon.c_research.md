# Research: sources/bpf-next/drivers/media/radio/radio-typhoon.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-typhoon.c`
- Purpose: ISA driver for the Typhoon/EcoRadio card, with very limited speaker-volume control and fake mute behavior.
- Key symbols/config: `typhoon_s_frequency()` uses a polynomial approximation of the card’s nonlinear tuning curve, `typhoon_s_mute_volume()` maps V4L2 volume to 2 hardware bits and retunes to `mutefreq` when “muted”; module params `io[]`, `radio_nr[]`, and `mutefreq`.
- Dependencies/integration: plugs into `radio-isa`; hardware interface is just a few direct port writes.
- Risks/study notes: there is no real mute line, so muting changes frequency as well as volume; only 4 volume levels exist; init rejects `mutefreq` outside 87–108 MHz, making that parameter part of correct device semantics.
