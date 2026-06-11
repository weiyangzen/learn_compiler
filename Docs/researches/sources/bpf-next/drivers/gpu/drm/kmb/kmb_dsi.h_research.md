# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_dsi.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_dsi.h`
Purpose: public interface and hardware/programming definitions for the KMB DSI block. Important symbols: DSI test codes, PLL/rate/time constants, `struct kmb_dsi`, numerous MIPI/DPHY enums, frame-control/config structs, MMIO bit helpers, and exported init/mode-set prototypes. Integration role: shared contract between `kmb_dsi.c` and the rest of the display driver. Risks/study notes: this is a dense controller ABI surface; incorrect field widths in helpers like `kmb_write_bits_mipi()` would silently damage register programming. The data/config structs document the driver’s internal programming model well and are the best entry point for studying the controller path.
