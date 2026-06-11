# Research: sources/bpf-next/drivers/input/mouse/synaptics.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/synaptics.h`
- Purpose: shared protocol/header definitions for the PS/2 Synaptics driver family.
- Important symbols/config: query IDs (`SYN_QUE_*`), mode bits (`SYN_BIT_*`), capability extractors (`SYN_CAP_*`, `SYN_EXT_CAP_*`), identity/model macros (`SYN_ID_*`, `SYN_MODEL_*`), packet type enum, and core structs `synaptics_hw_state`, `synaptics_device_info`, `synaptics_data`.
- Dependencies/integration/risk: consumed primarily by `synaptics.c`; correctness depends on bitfield layout matching vendor protocol exactly, so any macro error cascades into mis-decoding hardware identity, coordinate limits, button routing, and mode negotiation.
