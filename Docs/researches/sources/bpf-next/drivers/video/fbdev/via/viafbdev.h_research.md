# Research: sources/bpf-next/drivers/video/fbdev/via/viafbdev.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/viafbdev.h`
Purpose: shared internal types for the fbdev frontend and its subcomponents. Important symbols: version macros, `struct viafb_shared` (device routing, procfs entries, aux buses, chip/LVDS/TMDS state, acceleration hooks), `struct viafb_par`, and prototypes for LVDS GPIO-I2C helpers plus PCI probe/remove. Dependencies/integration: binds the main fbdev file to aux/LCD/acceleration/core layers. Risks/study notes: `viafb_par` duplicates pointers into `shared` and marks them “depreciated,” so readers should prefer `shared` fields to understand canonical ownership.
