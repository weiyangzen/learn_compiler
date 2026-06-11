# Research: sources/bpf-next/drivers/input/mouse/byd.h

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/byd.h`
- Purpose: Minimal internal header exposing `byd_detect()` and `byd_init()` for the `psmouse` stack.
- Important symbols/configuration: Only two function declarations and include guard.
- Dependencies/integration: Lets the main PS/2 mouse code conditionally compile and call the BYD protocol module.
- Risks/study notes: No shared structs or macros here; almost all protocol knowledge is intentionally private to `byd.c`.
