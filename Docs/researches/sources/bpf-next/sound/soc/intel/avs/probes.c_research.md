# Research: sources/bpf-next/sound/soc/intel/avs/probes.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/probes.c`
- Purpose: provides compressed-audio style extraction/probing support using the AVS probe module and an HDA host stream.
- Important symbols: `avs_dsp_init_probe()` builds a standalone `avs_probe_cfg`; `avs_probe_compr_*` callbacks manage stream open/free/set_params/trigger/pointer; `probe_cpu_dais` exposes a single capture-only DAI.
- Dependencies: probe/runtime structs from `messages.h`, HDA extended stream APIs, compress offload APIs, and module lookup helpers such as `avs_get_module_entry()`.
- Integration role: debug/observability path separate from normal PCM pipelines; it instantiates a single probe module instance and connects/disconnects extraction points through probe IPCs.
- Risks/study notes: only one extractor stream is allowed at a time via `adev->extractor`; free path disconnects only points matching the extractor vindex; first active probe stream disables D0ix and last one re-enables it; copy logic is circular-buffer aware but assumes user copy failures are partial-byte counts.
