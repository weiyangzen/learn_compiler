# Research: sources/bpf-next/drivers/media/pci/ttpci/Makefile

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/Makefile`
- Purpose: build rules for the TTPCI/SAA7146 budget DVB drivers.
- Important symbols/config:
  - Maps Kconfig symbols to objects: `budget-core.o`, `budget.o`, `budget-av.o`, `budget-ci.o`.
  - Adds include paths for DVB frontend, tuner, and common media headers.
- Dependencies/integration:
  - The extra `ccflags-y` explains why the driver can include many frontend headers without local relative paths.
- Risks:
  - Build depends on in-tree header layout under `drivers/media`.
- Study notes:
  - Minimal file, but it establishes that frontend coupling is compile-time, not modularized through local wrappers.
