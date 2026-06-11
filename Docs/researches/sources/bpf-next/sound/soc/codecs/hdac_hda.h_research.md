# Research: sources/bpf-next/sound/soc/codecs/hdac_hda.h

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/hdac_hda.h`
- Shared definitions for `hdac_hda.c`: DAI ID enum, per-DAI cached stream info, and the private container holding codec pointer, display-power flag, and device index.
- Integration role is internal state plumbing for the legacy-HDA ASoC bridge and its callers.
- Risks/study notes: the fixed DAI ID layout is part of the bridge’s internal mapping contract, so any new DAI class requires coordinated updates to multiple tables/switches.
