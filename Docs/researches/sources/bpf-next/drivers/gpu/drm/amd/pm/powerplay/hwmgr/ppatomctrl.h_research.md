# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.h

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.h`
- Purpose: defines the classic ATOM control data structures and function prototypes used across hwmgr implementations.
- Important symbols/configuration: clock-divider structs for multiple ASIC generations, memory-clock parameter structs, spread-spectrum mode enum, voltage table/layout structs, MC register/timing table structs, GPIO pin assignment, AVFS parameter carrier, and EDC leakage table carriers.
- Dependencies/integration: includes `hwmgr.h`; this header is the typed contract for the many BIOS query helpers in `ppatomctrl.c`.
- Risks/study notes: the header mixes multiple generations and naming styles in one namespace, so callers must choose the matching struct/function pair carefully; many structs directly encode firmware/BIOS ABI shape, so field sizes/order are compatibility-sensitive.
