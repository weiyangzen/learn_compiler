# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc_coefs.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc_coefs.c`
Purpose: Static FIR scaling coefficient tables for 3-tap and 5-tap DISPC filtering.

Important symbols/configuration: `coef3_M*` and `coef5_M*` tables define interpolation/downscaling kernels for various scaling factor buckets. `dispc_ovl_get_scale_coef()` maps an increment value (`inc / 128`) into one of those tables; it also special-cases extreme upscaling to avoid visible blockiness by preferring M11/M16/M19 tables.

Dependencies: Uses `struct dispc_coef` from `dispc.h` and is consumed by `dispc.c` scaling code.

Integration role: Data-only companion to the overlay scaling implementation. Hardware filter programming in `dispc.c` is table-driven through this file.

Risks: Behavior is opaque without hardware/filtering context; visual quality issues can stem from table selection even when logic is otherwise correct. The mapping ranges in `dispc_ovl_get_scale_coef()` are discrete, so changes alter image quality rather than basic functionality.

Study notes: This file matters when investigating visual artifacts, not control flow bugs. Pair it with `dispc_ovl_set_scale_coef()` in `dispc.c`.
