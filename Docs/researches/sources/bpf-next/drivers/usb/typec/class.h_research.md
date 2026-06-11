# Research: sources/bpf-next/drivers/usb/typec/class.h

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/class.h`
- Purpose: private data structure definitions for the Type-C class.
- Important symbols/configuration: defines `struct typec_port`, `typec_partner`, `typec_cable`, and `typec_plug`, including cached roles, PD/SVDM metadata, device linkage hooks, mux/switch/retimer handles, and per-parent altmode ID allocators.
- Dependencies/integration: shared by core Type-C class sources and helper drivers. The `is_typec_*()` and `to_typec_*()` helpers are widely used for runtime type checks and casts.
- Risks: `usb2_dev`/`usb3_dev` are single pointers rather than a list, explicitly noted as a limitation in the comment.
- Study notes: this header is the map for state ownership across the subsystem; many exported helpers in `class.c` mutate fields defined here.
