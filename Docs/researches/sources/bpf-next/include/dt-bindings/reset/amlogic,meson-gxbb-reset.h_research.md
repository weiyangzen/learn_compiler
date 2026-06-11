# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-gxbb-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-gxbb-reset.h`
Purpose: Meson GXBB reset-line IDs. Important symbols: many media/display/USB/CPU/audio/peripheral resets across `RESET0`..`RESET7`. Dependencies: none. Integration: DTS reset-controller consumers use these values. Risks/study: older Meson naming includes several media pipeline blocks (`DOS_RESET`, `AFIFO2`, `MALI_CAPB3`) that are easy to confuse with clocks rather than resets.
