# Research: sources/bpf-next/sound/soc/soc-link.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-link.c`
- Purpose: thin wrappers around `snd_soc_dai_link` PCM/compress callbacks, with uniform error reporting and rollback-aware per-substream/compr-stream progress markers.
- Important symbols/config:
  - `soc_link_ret()` standardizes error logs with function name and link name.
  - `soc_link_mark_push/pop/match` macros store the substream/cstream pointer into `rtd->mark_*` fields to record which phases completed.
  - Exposed wrappers: `snd_soc_link_init/exit`, `snd_soc_link_startup/shutdown`, `snd_soc_link_hw_params/hw_free`, `snd_soc_link_prepare`, `snd_soc_link_trigger`, and compressed-stream equivalents.
- Dependencies:
  - ASoC runtime structs, `dai_link->ops`, `dai_link->compr_ops`, PCM trigger enums, and `snd_soc_ret()` logging helper.
- Integration role:
  - Sits between generic PCM orchestration (`soc-pcm.c`) and machine-driver link callbacks, ensuring rollback only unwinds operations that actually succeeded.
  - Also supports compressed-stream startup/shutdown/set_params for links with `compr_ops`.
- Risks:
  - `snd_soc_link_trigger()` pops `startup` mark on stop-path commands, not `trigger`; that coupling is visible and worth checking against intended state bookkeeping.
  - Marking is single-pointer based, so it assumes one active relevant stream object per phase, matching current runtime model.
- Study notes:
  - This file is intentionally minimal; most behavior comes from machine driver ops and the caller’s rollback sequencing.
  - Good entry point for understanding how ASoC separates FE/BE orchestration from machine-specific link hooks.
