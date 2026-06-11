# Research: sources/bpf-next/sound/ac97/ac97_core.h

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97/ac97_core.h`
Small internal header exposing `snd_ac97_bus_scan_one()` and inline `ac97_ids_match()`. It is shared by bus and compat code; ABI-wise it codifies the vendor-ID matching rule via masked equality.
