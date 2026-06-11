# Research: sources/bpf-next/sound/soc/renesas/rcar/core.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/core.c`
- Purpose: driver spine for R-Car sound; defines module lifecycle sequencing, DAI parsing/registration, PCM ops, hw rules, kcontrol helpers, probe/remove/suspend, and the common “pipeline of modules” abstraction.
- Important symbols/config: `rsnd_mod_ops` call sequencing is driven by `rsnd_dai_call(...)` and per-op status bitfields in `rsnd.h`; `rsnd_mod_sequence` defines playback/capture order; channel/rate helpers (`rsnd_runtime_channel_*`, `rsnd_get_dalign`, `rsnd_get_busif_shift`) encode format and routing semantics; `rsnd_dai_probe()` parses both simple-card and audio-graph DT layouts; `rsnd_hw_params()` also handles DPCM FE/BE conversion bookkeeping and SRC ratio constraints.
- Dependencies/integration/risks: integrates every module probe/remove function, registers ASoC DAIs/components, and drives ADG suspend/resume. Study points: status machine prevents duplicate init/start/stop in shared-module topologies; TDM split/extend logic is distributed here and in SSI/SSIU; risks include complex FE/BE conversion rules, silent assumptions about DT numbering, and fallback behavior (`-EAGAIN` -> PIO) that changes runtime architecture.
