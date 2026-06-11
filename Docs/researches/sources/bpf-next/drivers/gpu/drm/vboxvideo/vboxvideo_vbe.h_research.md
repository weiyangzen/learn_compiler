# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_vbe.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_vbe.h`
- Purpose: VBE/VBox port and register constants for legacy mode programming and HGSMI/VBVA I/O.
- Important symbols: `VBE_DISPI_IOPORT_INDEX/DATA`, register indices `VBE_DISPI_INDEX_*`, interface IDs `VBE_DISPI_ID_HGSMI`, `VBE_DISPI_ID_ANYX`, and HGSMI ports `VGA_PORT_HGSMI_HOST/GUEST`.
- Dependencies/configuration: used in hardware probing, fallback modesetting, and HGSMI submission/IRQ acknowledgment.
- Integration role: hardware-facing constant definitions bridging the DRM driver to the emulated adapter interface.
- Risks: pure ABI constants; misuse would break host communication.
- Study notes: `VBE_DISPI_MAX_XRES/YRES` are both 16384 in this header.
