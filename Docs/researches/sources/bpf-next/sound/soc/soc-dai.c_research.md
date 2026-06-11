# Research: sources/bpf-next/sound/soc/soc-dai.c

Source group: `group-004385-6798c7e9c0ab`
Grouped report: `Docs/researches/groups/group-004385-6798c7e9c0ab_research.md`

## `sources/bpf-next/sound/soc/soc-dai.c`
- Purpose: thin DAI-facing API layer that normalizes calls into `snd_soc_dai_driver` ops/cops, tracks per-substream progression, and coordinates per-runtime DAI probe/remove/trigger/prepare/delay flows.
- Important symbols: wrappers such as `snd_soc_dai_set_sysclk()`, `snd_soc_dai_set_fmt()`, `snd_soc_dai_set_tdm_slot()`, `snd_soc_dai_prepare()`; auto-format helpers `snd_soc_dai_get_fmt_max_priority()`/`snd_soc_dai_get_fmt()`; lifecycle helpers `snd_soc_pcm_dai_probe()`, `snd_soc_pcm_dai_trigger()`, `snd_soc_pcm_dai_new()`.
- Configuration/state: `soc_dai_mark_push/pop/match` macros record which substream/cstream successfully reached `startup`, `hw_params`, `trigger`, or compressed-startup so rollback paths only unwind completed stages.
- Dependencies: depends on DAI driver op tables in `sound/soc.h`, runtime iteration macros from `soc-link.h`, and component fallbacks for sysclk/PLL; error reporting funnels through `snd_soc_ret()`.
- Integration role: used by `soc-core.c` and `soc-dapm.c` to apply negotiated formats, startup/shutdown DAIs, mute around trigger transitions, configure TDM/channel maps, and drive codec-to-codec pseudo-stream setup.
- Risks: many wrappers silently return `-ENOTSUPP`/`-EINVAL` if ops are absent, so callers must know which capabilities are optional; trigger rollback depends on correct mark bookkeeping; TDM default mask generation uses `(1 << slots) - 1`, so invalid large `slots` values would be problematic if not constrained earlier.
- Study notes: the most consequential path is `snd_soc_pcm_dai_trigger()` because it combines trigger ordering, trigger-controlled mute, and rollback semantics; `snd_soc_dai_stream_valid()` is also a key gate since unsupported streams become no-ops rather than hard failures.
