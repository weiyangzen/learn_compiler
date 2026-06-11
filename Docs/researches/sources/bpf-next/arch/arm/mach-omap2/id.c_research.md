# Research: sources/bpf-next/arch/arm/mach-omap2/id.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/id.c`
- Purpose: SoC identification, revision decoding, feature probing, die-ID extraction, and optional `soc_bus` registration.
- Important symbols: `omap_rev()`, `omap_type()`, `omap_get_die_id()`, per-family `*_check_revision()` and `*_check_features()`, `omap2_set_globals_tap()`, `omap_soc_device_init()`.
- Dependencies: TAP/control-module register access, SoC family helpers, CPU ID registers, feature bit macros from `control.h`, `CONFIG_SOC_BUS`.
- Integration role: foundational identification used by most other mach code for revision gates, errata, features, and human-readable SoC naming.
- Risks: many unknown chips fall back to latest-known revisions; `omap_type()` caches a static decoded value after first read; feature probing on AM35xx needs explicit fixups because status bits alias reserved zeros.
- Study notes: visible split between legacy OMAP2 hawkeye/prod-id table lookup and later family-specific switch-based decoding.
