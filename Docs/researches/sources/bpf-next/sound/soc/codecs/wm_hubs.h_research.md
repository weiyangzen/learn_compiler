# Research: sources/bpf-next/sound/soc/codecs/wm_hubs.h

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wm_hubs.h`
- Purpose: Shared state and API declarations for the WM899x hubs analogue helper code.
- Important symbols/configuration: `struct wm_hubs_data` must be first in a codec private-data struct; it stores DC-servo tuning/config, cache/class-W hooks, micbias delays, lineout state flags, completion/IRQ state, and component pointer. Exports include control/route setup, pdata application, bias helpers, class-W update, and headphone mux controls.
- Dependencies: Linux completion/list/interrupt support and ASoC control types.
- Integration role: Defines the memory layout and helper API that codec drivers must adopt to use `wm_hubs.c`.
- Risks: The “must be first element” requirement is structural and easy to violate during refactors. Several booleans materially affect runtime analog sequencing.
- Study notes: Cross-check each field with its actual use in `wm_hubs.c`; many are only meaningful when a codec chooses certain hardware capabilities.
