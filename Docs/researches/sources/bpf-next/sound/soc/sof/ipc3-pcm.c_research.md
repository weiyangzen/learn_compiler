# Research: sources/bpf-next/sound/soc/sof/ipc3-pcm.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc3-pcm.c`
- Purpose: IPC3 PCM stream control and DAI-link fixup logic.
- Important symbols: `sof_ipc3_pcm_hw_free()`, `sof_ipc3_pcm_hw_params()`, `sof_ipc3_pcm_trigger()`, `ssp_dai_config_pcm_params_match()`, `sof_ipc3_pcm_dai_link_fixup()`, and exported `ipc3_pcm_ops`.
- Dependencies: SOF PCM lookup helpers, firmware ABI/version state, topology-derived DAI config data, and ALSA runtime/hw_params APIs.
- Integration role: converts ALSA PCM lifecycle events into SOF IPC3 stream commands and constrains backend hardware params using topology DAI metadata.
- Risks: format mapping is explicit and rejects unsupported formats. DAI fixup behavior is large and type-specific; unsupported or partially initialized `dai->private` leads to `-EINVAL`. Some trigger ordering is altered for HDA/AMD-SDW backends by mutating FE link trigger policy.
- Study notes: `sof_ipc3_pcm_dai_link_fixup()` is effectively a topology-to-ALSA constraint translator; `hw_params()` is the direct DSP stream contract.
