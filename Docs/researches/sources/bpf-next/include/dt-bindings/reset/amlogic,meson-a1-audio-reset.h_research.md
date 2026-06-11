# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-audio-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-a1-audio-reset.h`
Purpose: Meson A1 audio-subsystem reset IDs. Important symbols: `AUD_RESET_*` for main audio pipelines and `AUD_VAD_RESET_*` for VAD-related blocks. Dependencies: none. Integration: DTS reset consumers inside the audio complex use these controller-local IDs. Risks/study: two distinct namespaces restart at zero in one file, so they must belong to different reset providers.
