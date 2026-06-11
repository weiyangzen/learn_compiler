# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca.h

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca.h`
Shared RT712 SDCA header: it defines the main private struct, optional DMIC subcomponent hooks, state for jack/DMIC/playback mutes, hardware/version IDs, SDCA function/entity IDs, vendor index registers, and sample-rate/quirk enums. It is the central contract between the transport (`rt712-sdca-sdw.c`) and codec logic (`rt712-sdca.c`), especially for VA/VB version branching and function-status handling. Study notes: unlike RT711, this design multiplexes several logical components through one private object, and the visible `rt712_sdca_jack_detect()` declaration is not implemented in this subset.
