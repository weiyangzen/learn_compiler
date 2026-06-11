# Research: sources/binutils-gdb/ld/emulparams/arc-nps.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arc-nps.sh`
Purpose: NPS-specific linker-script fragment for ARC, defining fixed overlays and CMEM/fmt-slot symbols. Key config: populates `OTHER_SECTIONS` only when relocating, with many `PROVIDE` symbols and hard-coded overlay/slot VMAs. Dependencies/integration: sourced by ARC NPS variants to extend linker scripts. Risks/study: hard-coded addresses and many generated symbols make ABI/layout very target-specific; only active in relocating links.
