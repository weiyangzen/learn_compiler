# Research: sources/bpf-next/include/sound/soc-link.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-link.h`
- Purpose: internal ASoC link-operation declarations for PCM and compressed streams.
- Important symbols/config: exposes init/exit, startup/shutdown, prepare, hw_params/hw_free, trigger, and compressed-stream startup/shutdown/set_params helpers for `snd_soc_pcm_runtime`.
- Dependencies/integration/risk: sits between generic runtime handling and per-link callbacks, complementing card/component/dai helper layers. Study note: this is orchestration API only; the actual policy and rollback behavior are implemented elsewhere.
