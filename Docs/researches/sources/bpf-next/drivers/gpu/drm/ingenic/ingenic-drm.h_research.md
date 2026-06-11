# Research: sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm.h

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm.h`
- Purpose: register definitions, bitfields, and small private API for the Ingenic DRM driver.
- Important symbols/config: full LCDC register map (`JZ_REG_LCD_*`), control/state/OSD/descriptor bit definitions, and helper prototypes for plane config/disable plus noncoherent-mapping policy.
- Dependencies: Linux bitops/types and external `ingenic_ipu_driver_ptr`.
- Integration role: shared hardware contract between the main driver and optional companion code.
- Risks: many packed fields are hand-coded shifts/masks; wrong use would silently misprogram hardware.
- Study note: this header is the key reference when decoding the hardware writes in `ingenic-drm-drv.c`.
