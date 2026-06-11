# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_priv.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_priv.h`
- Purpose: Private types, register definitions, bitfield macros, and helper prototypes for the CH7006 driver stack.
- Important symbols/configuration: `struct ch7006_priv`, `struct ch7006_mode`, `struct ch7006_tv_norm_info`, `struct ch7006_state`; macros like `bitf`, `bitfs`, `setbitf`, `round_fixed`, register constants `CH7006_*`.
- Dependencies/integration: Shared by both `ch7006_drv.c` and `ch7006_mode.c`; depends on public `dispnv04/i2c/ch7006.h` parameter definitions and DRM mode types.
- Risks: Dense macro layer hides bit packing/unpacking details; register layout is effectively the CH7006 ABI for this driver, so accidental edits have outsized impact.
- Study notes: Read this before `ch7006_mode.c`; it defines both the fixed-point utility model and the complete register namespace.
