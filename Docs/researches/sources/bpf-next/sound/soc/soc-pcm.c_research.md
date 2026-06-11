# Research: sources/bpf-next/sound/soc/soc-pcm.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-pcm.c`
- Purpose: core ASoC PCM orchestration for normal links and Dynamic PCM (DPCM), covering PCM creation, open/close, hw_params/hw_free, prepare, trigger sequencing, DAPM stream events, symmetry/MSB constraints, and FE/BE runtime graph management.
- Important symbols/config:
  - `snd_soc_runtime_calc_hw()` intersects CPU/CODEC capabilities into `snd_pcm_hardware`.
  - Non-DPCM paths center on `__soc_pcm_open()`, `__soc_pcm_hw_params()`, `__soc_pcm_prepare()`, and cleanup helpers.
  - Trigger ordering is configurable through `trigger[][]`, driven by component/link `trigger_start/stop`.
  - DPCM state machine uses `enum snd_soc_dpcm_state`, `users`, `be_start`, `be_pause`, `runtime_update`, and pending-trigger handling.
  - FE/BE graph management includes `dpcm_add_paths()`, `dpcm_prune_paths()`, `dpcm_be_connect/disconnect()`, `snd_soc_dpcm_runtime_update()`.
  - `soc_new_pcm()` selects normal vs dynamic PCM ops and wires optional component callbacks (`copy`, `mmap`, `sync_stop`, etc.).
- Dependencies:
  - ALSA PCM core, ASoC card/runtime/DAI/component APIs, DAPM, DPCM list macros, debugfs, pinctrl PM, delayed work, and per-link callback wrappers in `soc-link.c`.
- Integration role:
  - Central control plane for all ASoC PCM execution.
  - For static links, it validates and applies joint hardware constraints.
  - For dynamic links, it discovers active FE<->BE routes from DAPM topology and brings BE pipelines up/down incrementally.
- Risks:
  - Many paths reject `num_cpus > 1`; multicpu support is incomplete in several critical runtime update/debug paths.
  - DPCM logic is state-heavy and lock-sensitive; trigger deferral via `trigger_pending` indicates real race handling complexity.
  - `DPCM_MAX_BE_USERS` is fixed at 8, so unusually fan-in-heavy designs would hard-fail.
  - Channel/rate/format merging behavior differs when multi-codec links or `dpcm_merged_*` flags are involved, which can change FE-visible constraints significantly.
- Study notes:
  - Read in layers: normal PCM lifecycle first, then DPCM open/hw_params/prepare/trigger/close.
  - The FE/BE update functions (`dpcm_run_update_startup/shutdown`) are the core of dynamic path reconfiguration during DAPM route changes.
