# Research: sources/bpf-next/include/uapi/linux/arcfb.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/arcfb.h`
- Purpose: tiny framebuffer driver UAPI for ARCFB-specific controls.
- Important symbols/configuration: `FBIO_WAITEVENT` and `FBIO_GETCONTROL2`.
- Dependencies/integration: extends generic framebuffer ioctl space.
- Risks: no payload struct defined here for `FBIO_GETCONTROL2` beyond `size_t`; semantics must come from driver documentation/code.
- Study notes: this is a thin ioctl declaration header.
