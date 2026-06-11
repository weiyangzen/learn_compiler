# Research: sources/bpf-next/drivers/gpu/drm/tve200/tve200_drm.h

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tve200/tve200_drm.h`
- Purpose: shared register definitions, bitfields, private device struct, and forward declarations for TVE200.
- Key symbols: `struct tve200_drm_dev_private`, `TVE200_*` MMIO offsets/bit macros, `tve200_irq`, `tve200_display_init`.
- Dependencies/integration: consumed by both display and probe code; encapsulates pipe/connector/panel/bridge/clock/register pointers.
- Risks/study notes: comments expose hardware quirks, but only a subset of declared prototypes appear implemented in this prompt.
