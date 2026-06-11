# Research: sources/bpf-next/sound/soc/sof/ipc4-pcm.c

Source group: `group-004391-d009ed677e46`
Grouped report: `Docs/researches/groups/group-004391-d009ed677e46_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4-pcm.c`
- Purpose: IPC4 PCM runtime control: pipeline state transitions, chained-DMA special handling, DAI hw_param fixups, and playback delay/pointer reporting from FW registers or host-visible counters.
- Important symbols: `sof_ipc4_set_multi_pipeline_state()` batches trigger IPCs; `sof_ipc4_trigger_pipelines()` orders pause/run/reset by pipeline priority and reference counts; `sof_ipc4_chain_dma_trigger()` handles the no-DSP-processing path; `sof_ipc4_pcm_pointer()` computes host-vs-link delay using `sof_ipc4_timestamp_info`.
- Dependencies/configuration: uses topology-created `snd_sof_pipeline` lists, `pipeline_state_mutex`, FW register layouts from `ipc4-fw-reg.h`, counter callbacks from platform ops, and IPC/general-message macros.
- Integration role: exported as `ipc4_pcm_ops`, so this is the stream lifecycle implementation used by ALSA PCM callbacks for IPC4 devices.
- Risks and study notes: trigger state accounting is subtle (`started_count`/`paused_count`); ChainDMA diverges from normal pipeline semantics and depends on paired host/link pipelines both marked `use_chain_dma`; delay math intentionally clamps on wrap/invalid large deltas using `DELAY_BOUNDARY`/`DELAY_MAX`; timestamp support is disabled when FW ABI or host counter ops are missing.
