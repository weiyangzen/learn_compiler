# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.h

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.h`
Purpose: DISPC register map and register-address helper header.

Important symbols/configuration: Defines top-level register offsets (`DISPC_CONTROL`, `DISPC_CONFIG`, etc.), `struct dispc_coef` for FIR coefficients, and a large set of inline helpers translating logical channel/plane IDs into exact register offsets (`DISPC_DEFAULT_COLOR(channel)`, `DISPC_OVL_BA0(plane)`, `DISPC_FIR_COEF_*`, etc.).

Dependencies: Assumes OMAP DSS enums such as `enum omap_channel` and `enum omap_plane` are available. Consumers are primarily `dispc.c` and `dispc_coefs.c`.

Integration role: Encodes ABI-relevant MMIO layout knowledge in a reusable form. This file is the contract between logical DSS concepts and hardware register addresses.

Risks: Inline helpers call `BUG()` on unsupported channel/plane combinations, so callers must already know which registers exist for which block. Register offsets vary materially across plane/channel types, especially LCD2/LCD3 and writeback-related blocks.

Study notes: Treat this as a hardware address atlas. It is most useful while reading `dispc.c`; the inline functions explain why code branches by channel/plane.
