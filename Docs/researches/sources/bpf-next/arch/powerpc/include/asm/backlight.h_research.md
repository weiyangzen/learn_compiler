# Research: sources/bpf-next/arch/powerpc/include/asm/backlight.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/backlight.h`
Purpose: Kernel interface for PowerMac backlight control.

Important symbols/configuration: Globals `pmac_backlight`, `pmac_backlight_mutex`; control helpers like `pmac_backlight_key_*`, legacy brightness getters/setters, enable/disable calls.

Dependencies: Kernel-only; implementation lives in `platforms/powermac/backlight.c`.

Integration role: Declares cross-subsystem hooks for drivers/input/power management to manipulate PowerBook backlight state.

Risks: Global mutable device pointer plus global mutex makes ordering and lifetime external concerns.

Study notes: Interface-only header with inline convenience wrappers.
