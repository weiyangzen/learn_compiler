# Research: sources/bpf-next/drivers/input/mouse/focaltech.h

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/focaltech.h`
Purpose: small interface header exposing FocalTech detect/init entry points with config-gated inline fallback. Important symbols are `focaltech_detect()` and `focaltech_init()`. Dependencies are just `struct psmouse` consumers in the PS/2 core. Integration role: lets `psmouse-base.c` compile protocol table entries conditionally. Study note: unlike richer headers here, no protocol constants or state structs are exported because they stay private to the C file.
