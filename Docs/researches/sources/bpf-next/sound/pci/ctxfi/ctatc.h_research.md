# Research: sources/bpf-next/sound/pci/ctxfi/ctatc.h

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctatc.h`
Purpose: ATC public API and core object layout. Important symbols: `enum CTALSADEVS`, `struct ct_atc_pcm` for per-stream runtime resource holdings, and `struct ct_atc` as a large ops table plus embedded state for VM, resource managers, DAIOs, SUMs, SRCs, timer, and optional PM-visible PCM list. Integration role: defines the contract used by other ctxfi layers to manipulate playback/capture pipelines and hardware controls without depending on backend internals. Study notes: `struct ct_atc` is intentionally object-like; most behavior is late-bound through function pointers populated from `atc_preset`.
