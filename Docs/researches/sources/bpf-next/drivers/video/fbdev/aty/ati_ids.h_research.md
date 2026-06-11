# Research: sources/bpf-next/drivers/video/fbdev/aty/ati_ids.h

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/ati_ids.h`
- Purpose: shared list of ATI PCI device IDs, documented as synced from XFree86 and “currently” used by `radeonfb`.
- Key symbols: hundreds of `PCI_CHIP_*` constants covering Mach64, Rage128, Radeon, and integrated variants.
- Dependencies/integration: header-only identifier registry for other ATI fbdev code.
- Risks/study notes: purely manual data; staleness or naming drift is the main concern, not control flow.
